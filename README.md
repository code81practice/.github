# PRELCInterface_R1 — How It Works, Where It Is Fragile, and What the Java Upgrade Involves

**Scope:** everything under `PRELCInterface_R1/` (16 classes, ~3,000 lines) plus the three in-house jars it depends on (`InterfacesUtil.jar`, `Adapters.jar`, `soi.jar`).
**Date of analysis:** 2026-11-23.

**How this was derived.** Static analysis only: I read every source file and disassembled the jars with `javap`/`jdeps`. Nothing was executed, and I had no access to the database, the start scripts, or the contents of the `ET_PRELC_*` tables. Statements about runtime behaviour are therefore "what the code does when read", not "what was observed in production". Where I am inferring business intent rather than reading it from code, I say so.

---

## In short: what this interface does

PRELC keeps BSCS in step with the prepaid life cycle. When a prepaid subscriber's line has to be restricted, restored or closed, another system drops a file saying so, and PRELC makes the matching change in BSCS.

**Input.** Text files with one line per subscriber: the mobile number, an action code, and the date of the event.

**What it does with each line:**

| The file says | PRELC does in BSCS |
|---|---|
| Suspend the line | Turns on outgoing-call barring (service 21, "Grace 1"), waits for the network to apply it, then suspends the contract |
| Reactivate the line | Reactivates the contract, then removes the barring service |
| Deactivate the line | Deactivates the contract, then releases the mobile number |
| Switch a service on or off | Adds or removes that one service on the contract |

**How it works, in three steps:**

1. A **loader** reads each file and puts every line into a queue table (`ET_PRELC_WORK`) as "pending".
2. Five **managers** take pending lines from the queue and send the change to the BSCS customer-management server. Each line ends as "success", "error", or "waiting for a second step".
3. A **pending listener** comes back to the lines that are waiting and completes the second step once BSCS is ready.

**Output.** Changed contract, service and number statuses in BSCS, a status and error text on every queue row, and the input file moved to an archive folder marked `Processed` or `Failed`.

**What it does not do.** It does not rate, charge or bill anything, and it does not talk to the network directly. It only changes subscriber state in BSCS; BSCS provisioning then carries the change to the network.

The rest of this document explains each part in detail.

---

## 1. Summary

PRELC ("Prepaid Life Cycle") is a small batch interface that applies **prepaid life-cycle events to BSCS**. It picks up CSV files of `MSISDN, action code, date`, queues each line in an Oracle work table, and then calls the BSCS CMS server (through CIL over CORBA) to suspend, reactivate or deactivate the contract, or to switch a service on or off.

It runs as **three kinds of long-lived JVM processes** that communicate only through one table, `ET_PRELC_WORK`:

| Process | Main class | Instances | Job |
|---|---|---|---|
| Loader | `loader.PreLCLoaderListner` | 1 | Find files, parse them, insert rows in state `P` |
| Manager | `manager.PreLCManagerListener <1..5>` | 5 (one per instance id) | Take `P` rows for its instance and call CMS |
| Pending listener | `manager.PendingRequestsListener` | 1 | Finish two-step requests parked in state `T` |

The five things that matter most for the upgrade:

1. **There is no original source.** `src/` is a JD-Core 0.6.2 decompile of `lib/PRELCInterface.jar` (built 2011-03-01). It does not compile into a working program as it stands (section 8.1).
2. **`bin/` is not a usable build.** Its classes are Eclipse "Unresolved compilation problem" stubs that throw `java.lang.Error`. The only working artifact is `lib/PRELCInterface.jar`.
3. **CORBA is the hard blocker for any JDK newer than 8.** The CMS call path uses `org.omg.CORBA`, which was removed from the JDK in Java 11. `jdeps` against JDK 21 reports it as "not found" (section 8.2).
4. **Several defects can lose or duplicate work**: a CMS outage turns every pending request into a terminal error, one bad row can kill a manager in a restart loop, and the "temporary state expiry" logic has never worked (section 7).
5. **The existing Java 5 bytecode does not itself need changing** to load on a modern JVM. The work is in the dependencies (ORB, JDBC driver, log4j) and in recovering a trustworthy source baseline.

---

## 2. Business context (telecom view)

A prepaid subscriber's balance and validity live in the charging system (IN), but the subscriber also exists in BSCS as a **contract** with a status, a set of **services**, and **resources** (MSISDN, SIM). When the charging system moves a subscriber through its life cycle, BSCS has to follow so that billing, provisioning and number management stay consistent.

The stages this interface implements:

| Life-cycle event | What PRELC does in BSCS |
|---|---|
| Validity expired (subscriber must be restricted) | Activate the barring service (SNCODE 21), wait for provisioning, then **suspend** the contract |
| Subscriber recharged (restriction lifted) | **Reactivate** the contract, then remove the barring service |
| Subscriber expired for good | **Deactivate** the contract, then release the MSISDN |
| Service-level event | **Provide** or **deactivate** one service (SNCODE taken from configuration) |

Notes on the inferences in that table:

- **The source system is not visible in the code.** The loader only runs a configured shell command and reads whatever file names it prints. Given the name, and that `Adapters.jar` also contains adapters for the charging system (CAI, UCIP, VCIP), the files almost certainly come from the prepaid charging system. Confirm with whoever owns the feed.
- **SNCODE 21 is hardcoded** as the barring service. `MPUSNTAB` confirms what it is: description `Grace 1`, short code `BAOC` (barring of all outgoing calls). So this is the first grace stage of the prepaid life cycle: the subscriber can still receive calls but cannot make them. My earlier guess that it was a "hotline" redirect was wrong.
- **Why bar first, then suspend.** Activating a service creates a provisioning request towards the network. The code waits until BSCS has no outstanding request row for the contract before issuing the next state change, so the two changes are never in flight together.

BSCS terms used below:

| Term | Meaning |
|---|---|
| `CO_ID` | Contract id |
| `CH_STATUS` in `CURR_CO_STATUS` | Contract status: `a` active, `s` suspended, `d` deactivated |
| SNCODE | Service code |
| `MDSRRTAB` | BSCS provisioning request table (requests towards the network) |
| CMS / CIL / SOI | BSCS customer-management server, its command interface, and the CORBA object interface used to call it |
| `DN_STATUS` in `DIRECTORY_NUMBER` | Status of the MSISDN as a resource |

---

## 3. Architecture

```mermaid
flowchart LR
    SRC[Source system<br/>CSV files] -->|files on disk| LDR[Loader<br/>PreLCLoaderListner]
    LDR -->|insert state P| WORK[(ET_PRELC_WORK)]
    LDR -->|one row per file| LOG[(ET_PRELC_LOADER)]
    LDR -->|mv to archive| ARC[Archive directory]
    WORK -->|P rows, instance 1..5| MGR[Manager x5<br/>PreLCManagerListener]
    MGR -->|S / E / T| WORK
    WORK -->|T rows, all instances| PND[Pending listener<br/>PendingRequestsListener]
    PND -->|S / E| WORK
    MGR -->|CIL over CORBA| CMS[BSCS CMS server]
    PND -->|CIL over CORBA| CMS
    MGR -.->|direct SQL reads| BSCS[(BSCS tables)]
    PND -.->|direct SQL reads<br/>and one direct UPDATE| BSCS
    CFG[(ET_PRELC_CONFIGURATION<br/>ET_PRELC_ACTIONS)] -.-> LDR & MGR & PND
```

### 3.1 Code layout

All paths are under `src/eg/com/etisalat/provisioning/interfaces/prelc/`.

| Package | Class | Role |
|---|---|---|
| `loader` | `PreLCLoaderListner` | `main` for the loader; endless loop |
| `loader` | `PreLCLoader` | File parsing, insert into work table, archiving |
| `manager` | `PreLCManagerListener` | `main` for a manager; validates the instance argument and loops |
| `manager` | `PreLCManager` | The core decision logic for `P` rows |
| `manager` | `PendingRequestsListener` | `main` and logic for `T` rows |
| `cms` | `CMSUtil` | Thin wrapper over `ContractFacade` / `ServiceFacade` from `Adapters.jar` |
| `util` | `ContractInfo` | Direct SQL lookups: contract id, contract status, barring status |
| `util` | `ContractResources` | Direct SQL update of `DIRECTORY_NUMBER.DN_STATUS` |
| `util` | `PreLCDAO` | Generic `executeUpdate` on a SQL string |
| `configuration` | `ConfigurationParameters` | Singleton loaded once from `ET_PRELC_CONFIGURATION` and `ET_PRELC_ACTIONS` |
| `model` | `PreLCRequest`, `PreLCWorker`, `PreLCActionsModel`, `PreLCLoaderModel` | Plain data holders |

### 3.2 Dependencies

| Jar | What it is | Used by PRELC for |
|---|---|---|
| `InterfacesUtil.jar` | In-house framework shared by the "provisioning interfaces" family | `DBAccess` (JDBC connect), `DBFacade`, `ApplicationLogger` (log4j wrapper), `AbstractLoader` (file listing and archiving), `intialization.properties` |
| `Adapters.jar` | In-house integration layer (337 files) | Only `ContractFacade` and `ServiceFacade`, which lead to `ContractService`, the CIL commands and the CORBA connection |
| `soi.jar` | BSCS SOI CORBA stubs (`com.lhs.ccb.soi.*`) | The CORBA interface to CMS |
| `ojdbc14.jar` | Oracle JDBC driver for Java 1.4 | Database |
| `log4j-1.2.8.jar` | Logging | `ApplicationLogger` and the adapters |
| `commons-*`, `mysql-connector-java-3.0.8` | Old utility jars | Referenced by other parts of `Adapters.jar`; not on the PRELC call path as far as I can see |

No ORB jar is bundled, so the application relies on the ORB built into the JDK (configured for JDK 1.5.0_16 in `.classpath`).

---

## 4. Data model

The DDL is not in the project. The columns below are reconstructed from the SQL in the code.

### 4.1 `ET_PRELC_WORK` (the queue)

| Column | Set by | Meaning |
|---|---|---|
| `REQUEST` | Loader, from sequence `workLC_autonumber` | Request id |
| `MSISDN` | Loader, file column 1 | Subscriber number |
| `REQUEST_LEVEL` | Loader, from `ET_PRELC_ACTIONS.AC_LEVEL` | `Contract` or `Service` |
| `ACTION` | Loader, from `ET_PRELC_ACTIONS.AC_REMARK` | `S` suspend, `A` activate, `D` deactivate |
| `DATA` | Loader, from `ET_PRELC_ACTIONS.AC_DATA` | SNCODE for service-level requests |
| `ENTRY_DATE` | Loader, `sysdate` | When queued |
| `ACTUAL_DATE` | Loader, file column 3 | Event date from the source |
| `STATE` | All three processes | `P`, `T`, `S`, `E` (section 4.4) |
| `ERROR` | Manager / pending listener | Error text |
| `PROCESSED_DATE` | Manager / pending listener | When the state last changed |
| `FILENAME` | Loader | Source file |
| `INSTANCE_ID` | Loader | Which manager (1..5) owns the row |

### 4.2 `ET_PRELC_ACTIONS` (action-code mapping)

Columns `AC_CODE`, `AC_DATA`, `AC_LEVEL`, `AC_REMARK`. It translates the numeric action code in the file into a level, an action letter and an optional SNCODE. The actual rows (queried 2026-11-23):

| Code in file | Level | Action | SNCODE | Meaning |
|---|---|---|---|---|
| 9 | Contract | `D` | | Deactivate the contract |
| 10 | Contract | `S` | | Suspend the contract |
| 11 | Contract | `A` | | Reactivate the contract |
| 99 | Service | `D` | 21 | Remove outgoing-call barring (leave Grace 1) |
| 100 | Service | `A` | 21 | Apply outgoing-call barring (enter Grace 1) |

The source can therefore drive the grace stage on its own (codes 100 and 99) as well as the full suspend and reactivate flows. The contract codes 9, 10 and 11 are the same numbers as the configured reason codes for deactivation, suspension and reactivation. The unused fields in `PreLCLoader` (`"#70#,#71#,#72#"`, `loader/PreLCLoader.java:36`) are leftovers and do not match the real codes.

### 4.3 `ET_PRELC_CONFIGURATION`

Columns are `ATTRIBUTE`, `DESCRIPTION`, `VALUE`. The code reads it with `SELECT *` and by position (column 1 is the key, column 3 the value). Values as queried on 2026-11-23:

| Key | Value | Used for | Actually used? |
|---|---|---|---|
| `PreLC_FILE_PREFIX` | `/BSCS_WORK/WORK/INTERFACES/PRELC/INPUT/` | Input directory | Yes |
| `PreLC_FILE_ARCHIVE_PREFIX` | `/BSCS_WORK/WORK/INTERFACES/PRELC/PROCESSED/` | Archive directory | Yes |
| `PreLC_GET_FILES_CMD` | `load.sh` | Script that prints the file names to load | Yes |
| `PreLC_WAIT_TIME` | 30 | Manager sleep in seconds when its queue is empty | Yes |
| `PreLC_LOADER_WAIT_TIME` | 0 | Loader sleep | **No**, only logged at startup |
| `SUSPENSION_REASON` | 10 | Reason code passed to CMS | Yes |
| `REACTIVATION_REASON` | 11 | Reason code passed to CMS | Yes |
| `DEACTIVATION_REASON` | 9 | Reason code passed to CMS | Yes |
| `ACCEPTABLE_ERRORS` | Long list of CMS messages (below) | "Expected" errors | Read, but no useful effect, and harmful in one case (section 7, items 10 and 21) |
| `PENDING_MINUTES` | 5 | Pending-listener sleep in minutes | Yes |
| `PENDING_DAYS` | 5 | Expiry for `T` rows | Read, but the code using it is broken (section 7, item 3) |
| `PENDING_WAIT_TIME` | 10 | | **No**, never read |
| `BARRING_OUTGOING_SNCODE` | 21 | | **No**. The code has no such key; 21 is hardcoded |

Points from the real values:

- **`load.sh` is given without a path**, so it is resolved through the `PATH` or working directory of the loader process. Its contents decide which files are picked up and how fast the loader loops (the Java loop itself never sleeps, and the configured loader wait is 0 and unused). I have not seen the script.
- **`ACCEPTABLE_ERRORS`** lists the business rejections the team expects from CMS: service already activated, service not provisioned for contract, no active contract found for the MSISDN, invalid state transitions (`suspended,suspended` and `active,active`), `RC6620-001` invalid service status change, and `RC6020-005` contract not in state 'onhold' or 'active'. These are all "already in the target state" or "nothing to act on" cases, which tells us what the original authors wanted to treat as harmless.
- **Every row appeared twice in the query output.** If the table really holds duplicates it does no harm (the last value read wins), but check with `SELECT attribute, COUNT(*) FROM et_prelc_configuration GROUP BY attribute`.

Other objects: `ET_PRELC_LOADER` (`FILENAME, LOAD_DATE, STATUS, RECNUM, NOTE`), one row per processed file.

### 4.4 Request state machine

```mermaid
stateDiagram-v2
    [*] --> P: loader inserts
    P --> S: single-step action succeeded
    P --> T: first step done, second step needed
    P --> E: validation failed or CMS threw
    T --> S: second step done
    T --> E: contract in unexpected status
    T --> T: still waiting (retried every cycle)
    S --> [*]
    E --> [*]
```

`E` is terminal. Nothing in the code retries or re-queues an errored request.

### 4.5 BSCS tables touched directly

| Table | Access | Purpose |
|---|---|---|
| `DIRECTORY_NUMBER`, `CONTR_SERVICES_CAP` | Read | MSISDN to `CO_ID` |
| `CURR_CO_STATUS` | Read | Contract status |
| `PR_SERV_STATUS_HIST`, `PROFILE_SERVICE` | Read | Is service 21 active or suspended |
| `MDSRRTAB` | Read | Is a provisioning request outstanding |
| `CONTRACT_ALL` | Read (`getRatePlanID`, unused) | Rate plan |
| `DIRECTORY_NUMBER` | **Write** (`DN_STATUS`) | Release the number after deactivation |

---

## 5. Flow by flow

### 5.1 Loader

Entry point: `loader/PreLCLoaderListner.java:13`. It takes one argument that must be an integer greater than zero. The code calls it `numberOfThreads`, but it is only validated and never used; the loader is single-threaded.

1. **Load configuration** (`loader/PreLCLoader.java:74`). Opens a connection, builds the `ConfigurationParameters` singleton, closes the connection. The singleton is cached for the life of the JVM, so configuration changes need a restart.
2. **Loop forever** (`loader/PreLCLoaderListner.java:38`):
   1. `LoadFiles(PreLC_GET_FILES_CMD)` runs the configured command with `Runtime.exec`, waits for it, and treats each line of its output as a file name.
   2. `parseFiles(list)` handles each file as below.
   3. There is **no sleep in the Java loop**. Any pacing has to come from the shell command itself.
3. **Per file** (`loader/PreLCLoader.java:98`):
   1. **Pick the manager instance from the last character of the file name**: `0`/`1` go to instance 1, `2`/`3` to 2, `4`/`5` to 3, `6`/`7` to 4, `8`/`9` to 5. Any other ending gives instance 0, which no manager ever reads.
   2. **Parse** (`:188`). Read `PreLC_FILE_PREFIX + fileName`, skip empty lines, split on `,`. Field 0 is the MSISDN, field 1 the action code, field 2 the date in `yyyyMMddHHmmss`. One malformed line fails the whole file.
   3. **Insert** (`:258`). Open a new connection with auto-commit off. For each line, look up the action code (contract actions first, then service actions) and insert into `ET_PRELC_WORK` with state `P`.
   4. **Always, in `finally`** (`:150`): insert a row into `ET_PRELC_LOADER` with status `Processed` or `Failed`, **commit**, then archive with `mv <prefix><file> <archivePrefix><file>.<status>`.

Example input line: `201112345678,10,20260115093000` (suspend this number, event dated 15 January 2026 09:30:00).

### 5.2 Manager: the main loop

Entry point: `manager/PreLCManagerListener.java:17`. The argument is the instance id and must be `1` to `5`. The process opens one JDBC connection, keeps it for its whole life, and calls `populateRequest(instance)` in an endless loop.

Each call to `populateRequest` (`manager/PreLCManager.java:168`):

1. **Fetch** all rows with `STATE='P'` for this instance, ordered by `ACTUAL_DATE` (`:106`). There is no row limit and no filter on the date.
2. If there are none, **sleep** `PreLC_WAIT_TIME` seconds and return.
3. For each row, resolve the **contract id** from the MSISDN (`util/ContractInfo.java:24`): join `DIRECTORY_NUMBER` to `CONTR_SERVICES_CAP` where `CS_DEACTIV_DATE IS NULL`. No contract means state `E`, "can not get contract ID".
4. Branch on `REQUEST_LEVEL` and `ACTION` (sections 5.3 to 5.6).
5. If an error message was set, write state `E` (`:395`). Otherwise call `finalizeRequest` (`:371`), which sets state `S` **unless the row is already `T`**. That guard is how the two-step flows keep their `T` state.
6. If anything throws, catch it and write state `E` with the exception message (`:338`).

### 5.3 Contract suspension (`Contract` / `S`)

```mermaid
flowchart TD
    A[P row, action S] --> B{Service 21 active?}
    B -- yes --> C[CMS: suspend contract] --> S1[state S]
    B -- no --> D[CMS: provide service 21] --> T1[state T]
    T1 --> E{Pending listener:<br/>any MDSRRTAB row for CO_ID?}
    E -- yes --> T1
    E -- no --> F{Contract status = a?}
    F -- yes --> G[CMS: suspend contract] --> S2[state S]
    F -- no --> X[state E]
```

- Manager side: `manager/PreLCManager.java:228`. The barring check is `util/ContractInfo.java:368`.
- Pending side: `manager/PendingRequestsListener.java:133`.
- If barring is already active, the manager suspends immediately, without checking for an outstanding provisioning request.

### 5.4 Contract reactivation (`Contract` / `A`)

```mermaid
flowchart TD
    A[P row, action A] --> B{Contract status = s?}
    B -- no --> X1[state E]
    B -- yes --> C[Read: is service 21 suspended?]
    C --> D[CMS: activate contract]
    D --> E{Was service 21 suspended?}
    E -- no --> S1[state S]
    E -- yes --> T1[state T]
    T1 --> F{Pending listener:<br/>MDSRRTAB row for CO_ID?}
    F -- yes --> T1
    F -- no --> G{Contract status = a?}
    G -- no --> X2[state E]
    G -- yes --> H{Service 21 active?}
    H -- no --> S2[state S]
    H -- yes --> I[CMS: deactivate service 21] --> S3[state S]
```

- Manager side: `manager/PreLCManager.java:244`. Pending side: `manager/PendingRequestsListener.java:176`.
- The logic is the mirror of suspension. Suspending a contract suspends its services, including barring. Reactivating brings barring back as active, so it must be removed afterwards, once provisioning has settled.

### 5.5 Contract deactivation (`Contract` / `D`)

1. **Validity check** (`manager/PreLCManager.java:52`): at least one `CONTR_SERVICES_CAP` row for the contract must have `CS_ACTIV_DATE` earlier than the request's `ACTUAL_DATE`. This stops a stale deactivation from hitting a number that was re-activated after the event. If the check fails, state `E`.
2. **CMS: deactivate contract**, then state `T`.
3. **Pending listener** (`manager/PendingRequestsListener.java:104`) runs a **direct SQL update**: `UPDATE directory_number SET dn_status='d' WHERE dn_num=<MSISDN> AND dn_status='r'` (`util/ContractResources.java:32`).
4. If a row was updated, state `S`. If not, the row stays `T` and the update is attempted again on every cycle.

My reading of the intent: after BSCS deactivates the contract the number sits in an intermediate status `r`, and this step pushes it to `d` so prepaid numbers do not wait out the normal holding period. The queried database has 6,273 numbers in `r` and 1,272 in `d` (out of about 195,000), so both statuses are in real use, but the counts do not tell us what they mean. Confirm the meaning of `r` and `d` with a BSCS administrator. `changeIMSIStatus`, `changeSIMStatus` and `changeContractResources` are empty stubs, so nothing is done for the SIM.

### 5.6 Service-level requests (`Service` / `A` or `D`)

`manager/PreLCManager.java:288`. The SNCODE is the row's `DATA` value. `A` calls provide-service, `D` calls deactivate-service, and the row goes straight to `S` or `E`. There is no second step.

### 5.7 Pending listener loop

Entry point: `manager/PendingRequestsListener.java:503`. One process, one connection. Each cycle it fetches **all** `T` rows regardless of instance, applies the second step from 5.3 to 5.5, then sleeps `PENDING_MINUTES` minutes.

### 5.8 What happens inside a CMS call

`CMSUtil` delegates to `Adapters.jar`. Read from the bytecode:

| PRELC call | CIL commands issued | Notes |
|---|---|---|
| `suspendContract(msisdn, reason)` | `CONTRACTS.SEARCH` by `DIRNUM`, then `CONTRACT.WRITE` with `CO_STATUS=3` and `REASON` | |
| `activateContract(msisdn, reason)` | same, `CO_STATUS=2` | |
| `deactivateContract(msisdn, reason)` | same, `CO_STATUS=4` | |
| `provideService(msisdn, sncode)` | Search; if the service is on the contract, `CONTRACT_SERVICES.WRITE` to active; if not, check it is allowed for the rate plan, `CONTRACT_SERVICES.ADD`, then write status | Throws `error.business.service.already.activated` or `error.business.service.not.allowed.for.rate.plan` |
| `deactivateService(msisdn, sncode)` | Search, then `CONTRACT_SERVICES.WRITE` to status 4 | Throws `error.business.service.not.provisioned.for.contract` |

Every call ends with a CIL `commit`. On any SOI exception the adapter rolls back and throws.

Connection details:

- Parameters come from `config/cil/orb.properties` on the classpath: name-service address, `SOI_SERVER_NAME=CIL`, `SOI_VERSION=1_ERS_1`, and a password file.
- Sequence: `ORB.init`, resolve `NameService`, locate the service root, `loginShortI(user, password)`, get the service object.
- `ContractFacade` and `ServiceFacade` each create and cache their own adapter, so **each PRELC process holds two CMS sessions**. Five managers plus the pending listener is twelve sessions.

---

## 6. Runtime and operations

- **Start-up.** Seven JVMs in total. The start scripts are not in the project; they must exist on the server, together with the classpath that decides which property files win.
- **Database connection.** `DBAccess` reads `intialization.properties` from the classpath (user, password, an Oracle RAC connect descriptor) and uses `DriverManager` directly. No pool.
- **Logging.** `ApplicationLogger` builds a log4j `DailyRollingFileAppender` from the same property file. The copy bundled inside `InterfacesUtil.jar` points at an **ISP interface** log path and has `logLevel=ALL`. PRELC presumably runs with its own copy earlier on the classpath; check, because otherwise it logs into another interface's file.
- **Credentials in jars.** `InterfacesUtil.jar` contains a database user and password in clear text. `Adapters.jar` contains several `.pwd` files and the production name-service address. `DBAccess.connectToLocal()` has a UAT connection string and credentials hardcoded in the class.

---

## 7. Defects and risks in current behaviour

Ordered by impact. All are from reading the code; items 1 and 2 are worth confirming against incident history.

| # | Problem | Where | Consequence |
|---|---|---|---|
| 1 | **A CMS or CORBA outage turns pending work into terminal errors.** Any exception from the CMS call is caught and the row is set to `E`. Nothing retries `E`. | `manager/PreLCManager.java:338` | During an outage each manager drains its queue into `E`. Recovery needs manual SQL to reset rows. |
| 2 | **One bad row can kill a manager in a loop.** In the catch block, `acceptableErrors.contains(exp.getMessage())` throws a second `NullPointerException` when the message is null (any NPE has a null message). That escapes to `main`, which logs "Missing Argument (Action)" and calls `System.exit(0)`. The row is still `P`, so the restarted process hits it again. | `manager/PreLCManager.java:343`, `manager/PreLCManagerListener.java:48` | Example trigger: an action code missing from `ET_PRELC_ACTIONS` gives a null `REQUEST_LEVEL`. Misleading log line and exit code 0. |
| 3 | **The `T` expiry never works.** `setTempState` puts `select count(*)` in one variable and executes a different one that starts with `from`. The statement is invalid SQL, the exception is swallowed, nothing is updated. Even with the typo fixed, the conditions are contradictory and the row would stay `T`. | `manager/PendingRequestsListener.java:363` | `T` rows can stay forever and are re-polled every cycle. `PENDING_DAYS` has no effect. |
| 4 | **CMS and the work table are two separate transactions.** CMS commits first, then the row is updated. Failed updates are swallowed by `PreLCDAO.executeUpdate`. | `util/PreLCDAO.java:52` | If the update fails the row stays `P` and the action is sent again. No idempotency key. |
| 5 | **No reconnect.** JDBC and CORBA connections are opened once. After a database failover `fetchRequests` logs the error, returns an empty list, sleeps, and repeats forever. | `manager/PreLCManager.java:143` | Process looks alive but does nothing. |
| 6 | **Loader commits partial files.** If an insert fails midway, the `finally` block still commits, records `Failed`, and archives. | `loader/PreLCLoader.java:150` | The first rows of a failed file are processed. Re-dropping the file duplicates them. |
| 7 | **Loader can die on a malformed first file.** If parsing fails before any connection exists, `dbFacade` is null in `finally`, and again in the caller's `rollBackTransaction()`, which throws out of the endless loop. If it is not the first file, the stale closed connection makes the audit insert fail, the file is never archived, and it is picked up again immediately. | `loader/PreLCLoader.java:163`, `loader/PreLCLoaderListner.java:49` | Loader exits, or spins on one file. |
| 8 | **`ACTUAL_DATE` is not a schedule.** Rows are ordered by it but never filtered on it. | `manager/PreLCManager.java:114` | A future-dated event runs as soon as it is loaded. May be intended; confirm. |
| 9 | **Ordering across instances is not guaranteed.** Sharding is by file name, not by MSISDN. | `loader/PreLCLoader.java:115` | A suspend and a reactivate for the same number in different files can run in either order. |
| 10 | **`ACCEPTABLE_ERRORS` does nothing useful.** Both branches set state `E`; the only difference is whether single quotes are escaped. | `manager/PreLCManager.java:343` | Expected business errors (the configured list is all "already in target state" cases) look the same as real failures. |
| 21 | **An "acceptable" error containing a quote is never recorded.** For acceptable errors the message is put into the `UPDATE` without escaping. The configured list includes `Contract is not in state 'onhold' or 'active'`. If CMS returns exactly that text, the `UPDATE` is invalid SQL, the failure is swallowed, and the row stays `P`. | `manager/PreLCManager.java:345`, `:404` | The row is fetched again at once, with no sleep because the queue is not empty, so the manager would call CMS for it in a tight loop. Depends on the exact message text CMS returns; test it. |
| 11 | **SQL built by string concatenation**, including the MSISDN from the file and exception text. | Throughout; e.g. `util/ContractInfo.java:35`, `manager/PreLCManager.java:404` | SQL injection from file content, statements broken by a quote, and a hard parse per MSISDN on the BSCS database. |
| 12 | **Error text is truncated oddly.** Everything up to the first `]` is cut off, which was meant to strip the `[Req: n]:` prefix but also cuts CMS messages that contain brackets. | `manager/PreLCManager.java:399` | Lost diagnostic detail. |
| 13 | **`isPending` ignores request status.** Any `MDSRRTAB` row for the contract counts as pending. | `manager/PendingRequestsListener.java:307` | The queried database holds about 3,700 `MDSRRTAB` rows across statuses 2, 8, 11, 12, 15 and 1100, so rows clearly do linger there. Any contract with one of them can never leave `T`. Which statuses are final still needs a BSCS administrator. |
| 14 | **Direct update of a BSCS core table**, bypassing CMS, with no check that the number belongs to the contract just deactivated. | `util/ContractResources.java:40` | Unsupported write path; a risk whenever the BSCS data model changes. |
| 15 | **Deactivation `T` rows have no exit.** If the number is not in status `r`, the row stays `T` and is retried forever. | `manager/PendingRequestsListener.java:122` | Silent backlog. |
| 16 | **Scroll-sensitive, updatable cursors for plain reads** (`prepareStatement(sql, 1005, 1008)`), and statements closed before result sets. | Throughout | Unnecessary database cost; behaviour may differ on a newer driver. |
| 17 | **Unknown file endings are orphaned.** Instance 0 is never processed. | `loader/PreLCLoader.java:115` | Rows stay `P` forever. |
| 18 | **`sncode != ""` compares references**, so it is always true. | `manager/PreLCManager.java:292` | The "sncode is null" branch is dead; SNCODE 0 would be sent to CMS. |
| 19 | **Possible loss of time-of-day.** `ACTUAL_DATE` is read with `getDate()`. | `manager/PreLCManager.java:134` | The deactivation validity check may compare against midnight. Driver-dependent; add a test. |
| 20 | **Dead and misleading code.** `getMaxRequest` uses another interface's sequence, loader log always prints "records: 0", method names in log lines are wrong, `CMSDefines` is unused. | Various | Noise, and evidence the code was copied from sibling interfaces. |

---

## 8. Java upgrade assessment

Current state: source level Java 5 (JDK 1.5.0_16 in `.classpath`), jar built with Oracle JDeveloper 10g, class file version 49. The current LTS releases are Java 21 and Java 25.

### 8.1 First problem: there is no buildable source

Evidence:

- Every source file ends with a JD-Core 0.6.2 footer naming `PRELCInterface.jar` as its origin.
- CVS holds a single revision (1.1, 2019-10-03) of files decompiled from a 2011 jar.
- The classes contain a `void $init$()` method. That is how the JDeveloper compiler emitted field initialisers. In the jar, each constructor calls `$init$()`. In the decompiled source, **that call is missing from every constructor**, so a recompile leaves fields such as `logger` null and the first log call throws.
- `loadConfigurationParameters` and `PreLCDAO.executeQuery` are marked `// ERROR //` (the decompiler failed) and were rewritten by hand. `PendingRequestsListener.main` was also rewritten and differs from the jar: the jar calls `System.exit(0)` on failure, the source does not.
- `bin/` (dated 2022-09-23) holds classes whose bodies are `throw new Error("Unresolved compilation problem...")`.

So the first deliverable is a repaired source tree that compiles and is shown to behave like the 2011 jar. Section 5 of this document can serve as the specification for that comparison.

### 8.2 Compatibility findings

| Area | Finding | Action |
|---|---|---|
| **CORBA** | `org.omg.CORBA`, `org.omg.CosNaming`, `org.omg.PortableServer` are used by `Adapters.jar` and `soi.jar`. Removed from the JDK in Java 11. `jdeps` on JDK 21 reports them as not found. | Add a standalone ORB to the classpath and prove it interoperates with the CMS server's ORB. This is the main technical risk and should be prototyped first. |
| **Oracle JDBC** | `ojdbc14.jar` targets Java 1.4. `DBAccess` registers `oracle.jdbc.driver.OracleDriver` by hand. | Move to the driver matching the target JDK and database version. Re-test date handling (defect 19) and the scrollable cursors (defect 16). |
| **log4j 1.2.8** | End of life, with known vulnerabilities. `ApplicationLogger` uses the 1.x API directly. | Lowest-risk swap is a maintained 1.x-compatible replacement jar; a move to a current logging framework means editing `InterfacesUtil`. |
| **JDK internal API** | `Adapters.jar` uses `sun.misc.Signal` in `ApplicationEntryPoint`. Still available in JDK 21 via `jdk.unsupported`. | Not on the PRELC path. No action needed now. |
| **Bytecode level** | Version 49 classes load on current JVMs. | None for running; the compiler target changes once the source is rebuilt. |
| **Deprecated APIs** | `new Integer(int)`, raw collections, `Runtime.exec(String)`. | Compile warnings only. Clean up when touching the code. |
| **Default charset** | Files are read with the platform default; Java 18+ defaults to UTF-8. | Input is digits and commas, so no practical effect. Set the charset explicitly anyway. |
| **Unused jars** | `mysql-connector-java-3.0.8`, `commons-dbcp`, `commons-pool`, `commons-beanutils`, `commons-collections-3.1`, `commons-lang-2.1`. | Confirm with `jdeps` after the rebuild and drop what PRELC does not need. |
| **Shared jars** | `InterfacesUtil.jar` and `Adapters.jar` serve other interfaces too. | Decide whether to upgrade them once for the whole family or fork copies for PRELC. This is the main scoping decision. |

### 8.3 Suggested sequence

1. **Baseline what is running.** Collect the start scripts, classpath, JVM version, the property files in effect, and dumps of `ET_PRELC_CONFIGURATION` and `ET_PRELC_ACTIONS`.
2. **Recover the source.** Fix the `$init$` problem, put the project under a real build tool, compile on the current JDK, and compare against the 2011 jar.
3. **Build a test harness** before changing behaviour. Put `CMSUtil` and the SQL helpers behind interfaces so the state machine in sections 5.3 to 5.6 can be tested with fakes. Record the current behaviour, including the defects.
4. **Prototype the ORB on the target JDK** against a test CMS: login and one read-only command (`CONTRACTS.SEARCH`).
5. **Move the platform**: target JDK, ORB, JDBC driver, logging. No behaviour changes in this step, so any difference found in testing is a platform difference.
6. **Fix the defects** in section 7, at least items 1 to 7, as separate, reviewable changes.
7. **Structural improvements** from section 9.

Keeping steps 5 and 6 apart is the main thing. Mixing a platform move with behaviour changes makes regressions impossible to attribute.

### 8.4 Link to the EB26 upgrade

The same folder holds the BSCS R4 to EB26 documents. This interface is tied to BSCS in three ways that the EB26 programme needs to confirm, and I have not checked them against the FSPs or HLDs:

- **CIL commands and parameters**: `CONTRACTS.SEARCH`, `CONTRACT.WRITE`, `CONTRACT_SERVICES.ADD/WRITE/READ`, and the SOI version string `1_ERS_1`.
- **Direct table access**: the seven tables in section 4.5, especially `MDSRRTAB` and the write to `DIRECTORY_NUMBER`.
- **Whether CORBA access to CMS still exists** in the target release. If it does not, the ORB work in 8.2 is wasted and the adapter needs replacing instead.

If the Java upgrade and the EB26 cut-over are close in time, settle the third point before investing in the ORB.

---

## 9. Improvement areas beyond the defects

| Area | Today | Direction |
|---|---|---|
| **Retry model** | `E` is terminal for every cause | Separate business rejections (terminal) from technical failures (retry with a counter and back-off) |
| **Idempotency** | Re-sent actions fail with a business error | Read the current contract or service status first and treat "already in target state" as success |
| **Work claiming** | Static sharding by file-name digit, whole queue loaded into memory | Shard by MSISDN, fetch in batches, claim rows with `SELECT ... FOR UPDATE SKIP LOCKED` |
| **Process model** | Seven JVMs, twelve CMS sessions, busy loops | One service with a worker pool, or scheduled jobs; fewer CMS sessions |
| **Connections** | Opened once, never validated | Connection pool with validation; rebuild the CMS session on connection errors |
| **SQL** | Concatenated strings, scrollable cursors | Bind variables, forward-only read-only statements, try-with-resources |
| **BSCS writes** | Direct update of `DIRECTORY_NUMBER` | Use the supported CMS command for resource status if one exists |
| **Configuration** | Singleton cached forever, positional `SELECT *`, unused keys | Named columns, validation at start-up, remove dead keys, make SNCODE 21 configurable |
| **Secrets** | Clear text inside jars | External configuration and a secret store |
| **Observability** | Free-text logs at `ALL`, wrong method names, misleading fatal message | Structured log lines keyed by request id, counters per state, an alert on the age of the oldest `P` and `T` row |
| **File intake** | Shell command output, `mv` via `Runtime.exec`, whole-file failure on one bad line | Java NIO, per-line rejection into a reject file, duplicate-file detection on `ET_PRELC_LOADER` |
| **Exit codes** | `System.exit(0)` on fatal errors | Non-zero exit so the supervisor can tell a crash from a stop |

---

## 10. Questions to close with the team

1. Which system produces the files, how are they named, and what does `load.sh` do?
2. Are the service-level actions (codes 99 and 100) used in production, and how often?
3. How are the seven processes started and supervised, and on which JVM?
4. How many rows are in `E` and `T` today, and how old is the oldest `T` row? This shows whether defects 1, 3 and 15 bite in practice.
5. Is executing future-dated events immediately the intended behaviour?
6. How is `MDSRRTAB` purged, and do completed requests stay in it?
7. What do `DN_STATUS` values `r` and `d` mean in this installation, and is the direct update still wanted?
8. Does the original 2011 source exist anywhere (an old JDeveloper workspace, a backup of the CVS server)?
9. Are `InterfacesUtil.jar` and `Adapters.jar` in scope for the upgrade as shared components, and which other interfaces use them?
10. Will CMS still be reachable over CORBA after EB26?

---

## 11. Database check, 2026-11-23

Read-only queries were run and the results folded into the sections above. Summary of what they settled and what they did not.

**Confirmed**

| Topic | Result |
|---|---|
| Table columns | All four `ET_PRELC_*` tables match the structure reconstructed from the code. `ET_PRELC_WORK.DATA` is `VARCHAR2(50)`, `MSISDN` is `VARCHAR2(20)`. |
| Action codes | 9, 10, 11 at contract level; 99 and 100 at service level for SNCODE 21 (section 4.2). |
| Service 21 | `Grace 1` / `BAOC`: barring of all outgoing calls. |
| Configuration values | Section 4.3. Reason codes 10, 11, 9; manager wait 30 s; pending-listener cycle 5 min. |
| Unused keys | `PENDING_WAIT_TIME` and `BARRING_OUTGOING_SNCODE` exist in the table but the code never reads them. |

**Not settled**

- **Queue health.** `ET_PRELC_WORK` returned no rows, so the questions about stuck `T` rows and mass `E` rows cannot be answered from this database. With only about 195,000 directory numbers it looks like a test or UAT environment, not production; alternatively the table is purged by a housekeeping job. The same queries need to run on production.
- **File intake.** No results were given for `ET_PRELC_LOADER` or the orphaned-row queries. If they were empty too, that fits the same explanation.
- **`MDSRRTAB` statuses.** Rows exist in statuses 2, 8, 11, 12, 15 and 1100. Which of these mean "finished" or "failed" is not known, and it decides how bad defect 13 is.
- **`DN_STATUS` meanings.** Nine values are in use (`a`, `f`, `r`, `l`, `s`, `o`, `d`, `t`, `i`). The meaning of `r` and `d` in this installation is still open.

**Still needed**

1. The contents of `load.sh` and the directory it lives in.
2. The same queue-health and error queries on production (queries 2 to 5 from the earlier list).
3. `SELECT attribute, COUNT(*) FROM et_prelc_configuration GROUP BY attribute` to see whether the configuration rows are really duplicated.
4. From a BSCS administrator: the list of `MDSRRTAB` status codes and of `DN_STATUS` codes.
5. Indexes on the work table: `SELECT index_name, column_name, column_position FROM all_ind_columns WHERE table_name = 'ET_PRELC_WORK' ORDER BY index_name, column_position`. The managers filter on `STATE` and `INSTANCE_ID` on every cycle.

### 11.1 The queries and their results

These are the exact queries behind the findings above, with the output as received. All are read-only.

#### Query 1a: configuration

Supports section 4.3 and defects 10 and 21.

```sql
SELECT * FROM ET_PRELC_CONFIGURATION;
```

| ATTRIBUTE | DESCRIPTION | VALUE |
|---|---|---|
| `PreLC_FILE_PREFIX` | null | `/BSCS_WORK/WORK/INTERFACES/PRELC/INPUT/` |
| `ACCEPTABLE_ERRORS` | null | see below |
| `BARRING_OUTGOING_SNCODE` | null | 21 |
| `PreLC_WAIT_TIME` | Wait time before the next fetch in seconds | 30 |
| `PreLC_LOADER_WAIT_TIME` | Wait time before the next load in seconds | 0 |
| `PreLC_GET_FILES_CMD` | null | `load.sh` |
| `SUSPENSION_REASON` | null | 10 |
| `REACTIVATION_REASON` | null | 11 |
| `DEACTIVATION_REASON` | null | 9 |
| `PreLC_FILE_ARCHIVE_PREFIX` | PreLC_FILE_ARCHIVE_PREFIX | `/BSCS_WORK/WORK/INTERFACES/PRELC/PROCESSED/` |
| `PENDING_DAYS` | fetch period to update pending request(s) by during last day(s) | 5 |
| `PENDING_MINUTES` | fetch period to update pending request(s) by minutes | 5 |
| `PENDING_WAIT_TIME` | fetch period to update pending request(s) by seconds | 10 |

The output contained this set of 13 rows twice. It is shown once here.

Value of `ACCEPTABLE_ERRORS`, as returned (one string, wrapped in double quotes, with a line break before the last entry):

```text
"Service already activated,Failed due to non compensable component error. : CommonDomain.InvalidStateTransition: CommonDomain.InvalidStateTransition: suspended,suspended,no active contract found for msisdn,Failed due to non compensable component error. : RC6620-001: The Change of the Service Status deactive for a reason activation is not valid.: 4,deactive,1,activation,Failed due to non compensable component error. : RC6020-005: Contract is not in state 'onhold' or 'active',Failed due to non compensable component error. : RC6620-001: The Change of the Service Status active for a reason activation is not valid.: 2,active,1,activation,Service not provisioned for contract
Failed due TO non compensable component error. : CommonDomain.InvalidStateTransition: CommonDomain.InvalidStateTransition: active,active"
```

Two things to notice in that value. The entries are separated by commas, but several messages contain commas themselves, so the list cannot be split reliably; the code does not split it, it only checks whether the whole string contains the exception message. And the `RC6020-005` entry contains single quotes, which is what defect 21 is about.

#### Query 1b: action mapping

Supports section 4.2.

```sql
SELECT * FROM ET_PRELC_ACTIONS ORDER BY AC_LEVEL, AC_CODE;
```

| AC_CODE | AC_DATA | AC_LEVEL | AC_REMARK |
|---|---|---|---|
| 9 | 0 | Contract | D |
| 10 | 0 | Contract | S |
| 11 | 0 | Contract | A |
| 99 | 21 | Service | D |
| 100 | 21 | Service | A |

#### Query 2: queue health

Intended to show whether rows get stuck in `T` or pile up in `E` (defects 1, 3, 15).

```sql
SELECT state, request_level, action, COUNT(*) cnt,
       MIN(entry_date) oldest, MAX(entry_date) newest
FROM   ET_PRELC_WORK
GROUP  BY state, request_level, action
ORDER  BY state, request_level, action;
```

**Result: no rows.** The work table is empty in this database.

#### Query 3: error breakdown

Intended to separate business rejections from outages.

```sql
SELECT error, COUNT(*) cnt, MIN(processed_date) first_seen, MAX(processed_date) last_seen
FROM   ET_PRELC_WORK
WHERE  state = 'E'
GROUP  BY error
ORDER  BY cnt DESC
FETCH FIRST 30 ROWS ONLY;
```

**Result: no rows.**

#### Query 4: orphaned and future-dated rows

Intended to check defects 8 and 17.

```sql
SELECT instance_id, COUNT(*) FROM ET_PRELC_WORK WHERE state = 'P' GROUP BY instance_id;
SELECT COUNT(*) FROM ET_PRELC_WORK WHERE actual_date > entry_date + 1;
```

**Result: none was provided.** With the work table empty, these would return nothing and 0.

#### Query 5: file intake

Intended to show file naming, volumes and failed files (defects 6 and 7).

```sql
SELECT * FROM (SELECT * FROM ET_PRELC_LOADER ORDER BY load_date DESC) WHERE ROWNUM <= 30;
SELECT status, COUNT(*), SUM(recnum) FROM ET_PRELC_LOADER GROUP BY status;
```

**Result: none was provided.**

#### Query 6: table structure

Supports section 4.1 to 4.3.

```sql
SELECT table_name, column_name, data_type, data_length, nullable
FROM   all_tab_columns
WHERE  table_name IN ('ET_PRELC_WORK','ET_PRELC_LOADER','ET_PRELC_CONFIGURATION','ET_PRELC_ACTIONS')
ORDER  BY table_name, column_id;
```

| Table | Column | Type | Length | Nullable |
|---|---|---|---|---|
| ET_PRELC_ACTIONS | AC_CODE | NUMBER | 22 | N |
| ET_PRELC_ACTIONS | AC_DATA | NUMBER | 22 | Y |
| ET_PRELC_ACTIONS | AC_LEVEL | VARCHAR2 | 254 | Y |
| ET_PRELC_ACTIONS | AC_REMARK | VARCHAR2 | 1024 | Y |
| ET_PRELC_CONFIGURATION | ATTRIBUTE | VARCHAR2 | 100 | Y |
| ET_PRELC_CONFIGURATION | DESCRIPTION | VARCHAR2 | 4000 | Y |
| ET_PRELC_CONFIGURATION | VALUE | VARCHAR2 | 1000 | Y |
| ET_PRELC_LOADER | FILENAME | VARCHAR2 | 500 | N |
| ET_PRELC_LOADER | LOAD_DATE | DATE | 7 | Y |
| ET_PRELC_LOADER | STATUS | VARCHAR2 | 100 | Y |
| ET_PRELC_LOADER | RECNUM | NUMBER | 22 | Y |
| ET_PRELC_LOADER | NOTE | VARCHAR2 | 100 | Y |
| ET_PRELC_WORK | REQUEST | NUMBER | 22 | N |
| ET_PRELC_WORK | MSISDN | VARCHAR2 | 20 | N |
| ET_PRELC_WORK | REQUEST_LEVEL | VARCHAR2 | 50 | Y |
| ET_PRELC_WORK | ACTION | VARCHAR2 | 50 | Y |
| ET_PRELC_WORK | ENTRY_DATE | DATE | 7 | Y |
| ET_PRELC_WORK | ACTUAL_DATE | DATE | 7 | Y |
| ET_PRELC_WORK | STATE | VARCHAR2 | 20 | Y |
| ET_PRELC_WORK | ERROR | VARCHAR2 | 4000 | Y |
| ET_PRELC_WORK | PROCESSED_DATE | DATE | 7 | Y |
| ET_PRELC_WORK | FILENAME | VARCHAR2 | 4000 | Y |
| ET_PRELC_WORK | INSTANCE_ID | NUMBER | 22 | Y |
| ET_PRELC_WORK | DATA | VARCHAR2 | 50 | Y |

`REQUEST_LEVEL` and `ACTION` are nullable, which is what allows the unmapped-action-code case in defect 2 to be inserted at all.

#### Query 7a: what service 21 is

Supports section 2.

```sql
SELECT sncode, des, shdes FROM mpusntab WHERE sncode = 21;
```

| SNCODE | DES | SHDES |
|---|---|---|
| 21 | Grace 1 | BAOC |

#### Query 7b: number statuses in use

Supports section 5.5 and defects 14 and 15.

```sql
SELECT dn_status, COUNT(*) FROM directory_number GROUP BY dn_status;
```

| DN_STATUS | Count |
|---|---|
| a | 154,112 |
| f | 26,464 |
| r | 6,273 |
| l | 2,262 |
| s | 2,008 |
| o | 1,826 |
| d | 1,272 |
| t | 20 |
| i | 1 |

Total about 194,000 numbers, which is why this looks like a non-production database.

#### Query 7c: provisioning request statuses

Supports defect 13.

```sql
SELECT status, COUNT(*) FROM mdsrrtab GROUP BY status;
```

| STATUS | Count |
|---|---|
| 11 | 1,614 |
| 1100 | 1,206 |
| 12 | 735 |
| 8 | 81 |
| 2 | 48 |
| 15 | 6 |

Total 3,690 rows. The pending listener treats a contract as "still pending" if it has any row here, whatever the status.

---

## Appendix: quick reference

**State codes:** `P` pending, `T` temporary (awaiting second step), `S` success, `E` error.

**Action letters:** `S` suspend, `A` activate or reactivate, `D` deactivate.

**CMS contract status codes:** 2 active, 3 suspended, 4 deactivated.

**Entry points:**

```
java ... eg.com.etisalat.provisioning.interfaces.prelc.loader.PreLCLoaderListner 1
java ... eg.com.etisalat.provisioning.interfaces.prelc.manager.PreLCManagerListener <1..5>
java ... eg.com.etisalat.provisioning.interfaces.prelc.manager.PendingRequestsListener
```

**Classpath resources required at runtime:**

```
eg/com/etisalat/provisioning/interfaces/core/application/intialization.properties   (DB + logging)
config/cil/orb.properties                                                           (CMS connection)
config/cil/<password file named in orb.properties>
```
