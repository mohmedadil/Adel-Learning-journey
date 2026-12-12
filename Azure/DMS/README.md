# CloudMart --- Azure SQL Database Migration & Disaster Recovery

## Project Overview

This project modernizes CloudMart's two SQL Server databases and
implements and compares Azure SQL disaster recovery options.

### Databases

-   `LabSales`
-   `LabOps`

### Azure environment

  Component               Configuration
  ----------------------- ----------------------------------------
  Resource Group          `Adel-res`
  Primary SQL Server      `cloudmart-sql-primary`
  Primary Region          Sweden Central
  Secondary SQL Server    `sql-geo`
  Secondary Region        Australia East
  Database service        Azure SQL Database --- Single Database
  Service tier            General Purpose
  Compute tier            Serverless
  Hardware                Standard-series (Gen 5)
  Minimum vCores          0.5
  Maximum vCores          1
  Maximum database size   32 GB
  Auto-pause delay        60 minutes
  Backup redundancy       LRS

> The values above describe the lab configuration. Cost estimates later
> in this document are Pricing Calculator estimates, not actual Azure
> invoices.

------------------------------------------------------------------------

## Part 1 --- SQL Server Migration to Azure SQL Database

### Objective

Migrate `LabSales` and `LabOps` from SQL Server 2022 Developer running
on a Windows Server VM to Azure SQL Database.

### Migration process

1.  Prepared the source SQL Server databases:
    -   `LabSales`
    -   `LabOps`
2.  Prepared the Azure SQL logical server and target databases.
3.  Created the SQL authentication login used by the migration service
    on the source SQL Server.
4.  Configured Azure Database Migration Service (DMS) for an **offline
    migration**.
5.  Selected the source SQL Server and the Azure SQL Database targets.
6.  Ran the migration for both databases.
7.  Checked the migrated databases and their data in Azure SQL Database.

### Result

Both `LabSales` and `LabOps` were migrated to Azure SQL Database.

------------------------------------------------------------------------

## Part 2 --- Active Geo-Replication

### Objective

Configure Active Geo-Replication for `LabSales` and test a planned
failover and failback.

### Configuration

  Item                  Value
  --------------------- -------------------------
  Primary server        `cloudmart-sql-primary`
  Primary region        Sweden Central
  Secondary server      `sql-geo`
  Secondary region      Australia East
  Replicated database   `LabSales`
  Secondary access      Readable

### Implementation and validation

1.  Created a geo-replica of `LabSales` on `sql-geo` in Australia East.
2.  Connected to the secondary replica.
3.  Verified that the `Customers`, `Orders`, and `DrProbe` tables were
    available.
4.  Performed a planned failover to the secondary server:

``` bash
az sql db replica set-primary \
  --name LabSales \
  --resource-group Adel-res \
  --server sql-geo
```

5.  Inserted a test record on the new primary:

``` sql
INSERT INTO DrProbe (ID, Message)
VALUES (2, 'After Planned Failover - sql-geo');
```

6.  Verified that the test record appeared on the previous primary after
    replication.
7.  Performed failback to the original primary:

``` bash
az sql db replica set-primary \
  --name LabSales \
  --resource-group Adel-res \
  --server cloudmart-sql-primary
```

8.  Checked the replica link status. The reported state was `CATCH_UP`
    with `percentComplete` at `100`.

### Result

The planned failover and failback commands completed. The test record
was visible on the original primary after replication.

The final reported replication state was `CATCH_UP`; this status was
recorded as observed and was not treated as independent proof of a fully
synchronized replica.

------------------------------------------------------------------------

## Part 3 --- Azure SQL Failover Group

### Objective

Configure a Failover Group for both databases, test the listeners,
perform planned failover and failback, and verify writes after failover.

### Configuration

  Setting                     Value
  --------------------------- -------------------------
  Failover Group              `cloudmart-fog-adel`
  Primary server              `cloudmart-sql-primary`
  Primary region              Sweden Central
  Secondary server            `sql-geo`
  Secondary region            Australia East
  Databases                   `LabSales`, `LabOps`
  Failover policy             Manual
  Read-only endpoint policy   Disabled

### Listener endpoints

  Listener     Endpoint
  ------------ -----------------------------------------------------
  Read-write   `cloudmart-fog-adel.database.windows.net`
  Read-only    `cloudmart-fog-adel.secondary.database.windows.net`

### Implementation

1.  Created the Failover Group `cloudmart-fog-adel` on the primary SQL
    server.
2.  Added `sql-geo` as the secondary server.
3.  Added both `LabSales` and `LabOps` to the Failover Group.
4.  Set the failover policy to **Manual**.
5.  Connected to the secondary listener and verified connectivity.
6.  Performed a planned failover to `sql-geo`:

``` bash
az sql failover-group set-primary \
  --name cloudmart-fog-adel \
  --resource-group Adel-res \
  --server sql-geo
```

7.  Inserted test records on the new primary.

**LabSales:**

``` sql
INSERT INTO DrProbe (ID, Message)
VALUES (3, 'Failover Group Test - sql-geo');
```

**LabOps:**

``` sql
INSERT INTO DrProbe (ID, Message)
VALUES (2, 'Failover Group Test - sql-geo');
```

8.  Confirmed that both inserts succeeded.
9.  Performed planned failback to the original primary:

``` bash
az sql failover-group set-primary \
  --name cloudmart-fog-adel \
  --resource-group Adel-res \
  --server cloudmart-sql-primary
```

10. Connected through the read-write listener after failback.
11. Verified the connected server:

``` sql
SELECT
    @@SERVERNAME AS ConnectedServer,
    DB_NAME() AS DatabaseName;
```

The connection returned `cloudmart-sql-primary` and `master`.

12. Connected separately to `LabSales` and `LabOps` and checked their
    `DrProbe` records.

### Data validation

**LabSales** contained the following test messages:

-   `LabSales DR Test`
-   `After Planned Failover - sql-geo`
-   `Failover Group Test - sql-geo`

**LabOps** contained:

-   `LabOps DR Test`
-   `Failover Group Test - sql-geo`

### Result

-   Both databases were included in the Failover Group.
-   The read-write and read-only listener connectivity was tested.
-   Planned failover and failback completed.
-   Test writes on the secondary were visible after failback to the
    original primary.
-   After failback, the reported replication state was `CATCH_UP`.

The tested records were present after failback. No exact RPO or RTO
measurement was taken.

------------------------------------------------------------------------

## Part 4 --- Disaster Recovery Comparison

### Scenarios

The cost comparison uses the same database configuration for each
database entry.

  --------------------------------------------------------------------------
  Scenario              Sweden Central     Australia East    Total databases
                             (Primary)        (Secondary) 
  ----------------- ------------------ ------------------ ------------------
  No DR                              2                  0                  2

  Active                             2     1 (`LabSales`)                  3
  Geo-Replication                                         

  Failover Group                     2     2 (`LabSales`,                  4
                                                `LabOps`) 
  --------------------------------------------------------------------------

### Pricing Calculator assumptions

-   Azure SQL Database --- Single Database.
-   vCore purchasing model.
-   General Purpose, Serverless.
-   Standard-series (Gen 5).
-   Locally redundant configuration.
-   Minimum vCores: 0.5.
-   Maximum vCores: 1.
-   Database storage configured at 32 GB.
-   Log storage configured at 9.6 GB.
-   LRS backup storage redundancy.
-   Point-in-Time Restore additional storage: 0 GB.
-   Long-Term Retention: 0 GB.
-   Pay-as-you-go pricing.
-   The calculator entries used a monthly duration assumption of
    2,678,400 seconds (31 days). The calculator output showed 0.67
    billed vCores.

### Estimated costs

  Scenario                            Monthly estimate   Annual estimate
  --------------------------------- ------------------ -----------------
  No DR --- 2 databases                       \$586.43        \$7,037.16
  Geo-Replication --- 3 databases             \$879.64       \$10,555.68
  Failover Group --- 4 databases            \$1,172.86       \$14,074.28

### Regional cost breakdown

  Scenario              Sweden Central     Australia East   Monthly total
  ----------------- ------------------ ------------------ ---------------
  No DR               \$586.43 (2 DBs)                ---        \$586.43
  Geo-Replication     \$586.43 (2 DBs)    \$293.21 (1 DB)        \$879.64
  Failover Group      \$586.43 (2 DBs)   \$586.43 (2 DBs)      \$1,172.86

> The No DR estimate uses the two primary-database entries as the
> baseline. The Geo-Replication and Failover Group totals use the
> calculator totals supplied for three and four database entries
> respectively. These are estimates based on the selected calculator
> inputs and regional configuration, not guaranteed charges. Actual cost
> depends on workload, compute consumption, storage, backups,
> region-specific rates, and other billable resources. The estimates do
> not represent a measured production workload.

### Technical comparison

  ------------------------------------------------------------------------
  Area              No DR              Active            Failover Group
                                       Geo-Replication   
  ----------------- ------------------ ----------------- -----------------
  Secondary         None               One secondary for Secondary for
  database                             `LabSales`        both databases

  Cross-region copy No                 Yes, for          Yes, for both
                                       `LabSales`        databases

  Application       Primary database   Application must  Stable read-write
  endpoint          endpoint           manage            group listener
                                       primary/replica   
                                       endpoint          
                                       selection         

  Failover          Restore/recovery   Database-level    Group-level
                    process required   failover          failover

  Lab failover      Not applicable     Planned failover  Manual planned
  policy                               tested            failover tested

  Lab failback      Not applicable     Tested            Tested

  Cost              Lowest of the      Higher due to one Highest due to
                    three              secondary         two secondaries
  ------------------------------------------------------------------------

### Geo-Replication vs. Failover Groups

**Active Geo-Replication**

-   Provides a geo-secondary for an individual database.
-   Useful when only selected databases need a secondary copy.
-   The application or operator must manage connection changes during
    failover.
-   In this lab, it was configured and tested for `LabSales` only.

**Failover Groups**

-   Manage failover for a group of databases across two logical SQL
    servers.
-   Provide a read-write listener that follows the current primary.
-   Simplify application connectivity after a role change.
-   In this lab, both `LabSales` and `LabOps` were included and tested.

### RPO, RTO, and measured timings

RPO and RTO are important DR objectives, but they were **not measured
with a timed test** during this lab.

  Metric                              Lab result
  ----------------------------------- ------------------------------------------
  RPO                                 Not measured
  RTO                                 Not measured
  Geo-Replication failover duration   Not recorded
  Geo-Replication failback duration   Not recorded
  Failover Group failover duration    Not recorded
  Failover Group failback duration    Not recorded
  Data validation                     Test records were visible after failback

Do not interpret successful test-record replication as a measured RPO of
zero. Actual RPO/RTO depend on service behavior, replication state,
workload, and the failover procedure.

### Recommendation

For CloudMart's requirement to protect **both** `LabSales` and `LabOps`
and provide a stable application connection endpoint, the **Failover
Group** is the most suitable of the three options.

Reasons:

-   Both databases are protected by secondary replicas.
-   The read-write listener provides a stable endpoint for the
    application.
-   The lab verified planned failover, failback, and test writes for
    both databases.

The trade-off is cost: the calculator estimate is the highest because
the scenario includes four database entries. If the business only needs
DR for `LabSales`, Active Geo-Replication is a lower-cost alternative.
If DR is not required, No DR has the lowest estimated cost but does not
provide a geo-secondary.

------------------------------------------------------------------------

## Troubleshooting & Issues Faced

### 1. Connecting through the Failover Group read-write listener

**Issue:** An error (40971) occurred while attempting to connect through
the read-write listener with a database selected.

**Resolution:**

1.  Connected through the read-write listener with `master` selected.
2.  Verified the active server using:

``` sql
SELECT @@SERVERNAME AS ConnectedServer, DB_NAME() AS DatabaseName;
```

3.  Opened a separate connection and selected the required database
    (`LabSales` or `LabOps`) in the connection settings.

### 2. Switching databases with `USE`

**Issue:** `USE` does not switch the active database context in Azure
SQL Database in the same way as a traditional SQL Server connection
workflow.

**Resolution:** Opened a new connection and selected the target database
directly in the connection settings.

### 3. Private DNS resolution for the primary SQL server

**Issue:** Needed to verify that the SQL server hostname resolved
through the private endpoint.

**Verification command:**

``` powershell
nslookup cloudmart-sql-primary.database.windows.net
```

**Observed result:** The hostname resolved through
`cloudmart-sql-primary.privatelink.database.windows.net` to private IP
`10.0.1.4`.

**Resolution/validation:** Confirmed the private DNS resolution and
successfully connected through SSMS.

### 4. Replication state after failback

**Observation:** After failback, the Failover Group reported replication
state `CATCH_UP`.

**Handling:** Recorded the state as returned by Azure. Did not claim
that full synchronization had been independently verified solely from
that status.

### 5. RTO and RPO evidence

**Limitation:** Exact failover/failback durations and RPO/RTO were not
recorded during the practical tests.

**Handling:** Marked these values as not measured rather than estimating
or inventing timings.

------------------------------------------------------------------------

## Cleanup

After collecting screenshots and command outputs:

1.  Confirmed that the required project evidence was saved.
2.  Deleted the lab resources to avoid ongoing charges.
3.  The resource group used for the lab was `Adel-res`.

> If the resource group contains resources used by other projects,
> delete only the CloudMart resources instead of deleting the entire
> resource group.

------------------------------------------------------------------------

## Evidence / Screenshots

Add the screenshots captured during the lab to the repository and update
this section with their paths.

Suggested structure:

``` text
.
├── README.md
└── screenshots/
    ├── migration/
    ├── geo-replication/
    ├── failover-group/
    └── pricing/
```

Suggested evidence to include:

-   DMS migration completion and migrated databases.
-   Geo-Replication configuration and secondary database validation.
-   Geo-Replication planned failover and failback.
-   Failover Group configuration and listener endpoints.
-   Failover Group planned failover and failback.
-   `DrProbe` results from both databases.
-   Pricing Calculator results for the three scenarios.
