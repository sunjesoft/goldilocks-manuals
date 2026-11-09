<a id="1cb7da81f115c1e6"></a>

# 3. Compatibility and Operational Changes

> Source: [GOLDILOCKS 26c Release Note (en)](https://manual.sunjesoft.co.kr/goldilocks/26c_1/release_note/en/1cb7da81f115c1e6)  

[← 2. New Features and Enhancements](2-new-features-and-enhancements.md) · [Table of contents](README.md)

<a id="efb821ab6c753dab"></a>
## Platform, Transaction, and Server Configuration

<a id="538aecbc6a33bd62"></a>
### Changes to Release Platforms

HP, AIX, and PPC64 have been removed from the supported release platforms. The current release platform table in the manual lists linux-x86_64 for servers and Linux- and Windows-based client platforms. The appropriate package must be selected for the target installation environment.

For more information, refer to [Release Platform](../../en/part-01-getting-started/2-tutorial.md#7742f8fe048f39ac).

<a id="b0e65db9f5f3d6e7"></a>
### SERIALIZABLE Isolation Level No Longer Supported in Cluster Systems

The SERIALIZABLE transaction isolation level is no longer supported in cluster systems. In a cluster environment, READ COMMITTED must be used when setting the isolation level with SET TRANSACTION or SET SESSION CHARACTERISTICS AS TRANSACTION.  
The isolation level set using SET TRANSACTION applies to the next transaction and is restored to the default setting when that transaction ends.

For more information, refer to the isolation level sections in [SET TRANSACTION](../../en/part-03-sql-manual/20-sql-references-h-z.md#888a4ed5fbe91657) and [SET SESSION CHARACTERISTICS](../../en/part-03-sql-manual/20-sql-references-h-z.md#773850fc5692b5c6).

<a id="1cc5b8d3fb0e238d"></a>
### Default Value of DEFAULT_INDEX_PCTFREE

The default value of DEFAULT_INDEX_PCTFREE has been changed to 10. When PCTFREE is not explicitly specified during index creation, the value of this property is applied. Therefore, the updated default value of 10 also applies when PCTFREE is omitted from existing creation scripts.

For more information, refer to [DEFAULT_INDEX_PCTFREE](../../en/part-02-administration-manual/10-server-property.md#74782b3e0126d31c).

<a id="44405f11bc5874e5"></a>
### Default Value of DEFAULT_MAXTRANS

The default value of DEFAULT_MAXTRANS has been changed to 32. When MAXTRANS is not explicitly specified during table or index creation, the value of this property is applied.

For more information, refer to [DEFAULT_MAXTRANS](../../en/part-02-administration-manual/10-server-property.md#c44fafa3bbc35d7b).

<a id="381fe9a0a11a667e"></a>
### Name and Default Value of BUFFER_DIRTY_PAGE_LIMIT

INCREMENTAL_CHECKPOINT_CRITERIA has been renamed to BUFFER_DIRTY_PAGE_LIMIT, and its default value has been changed to 0. The previous name is documented as an alias in the manual.

This property determines when to perform an incremental checkpoint based on the number of modified pages in the buffer cache. The default value of 0 represents infinity, meaning that an incremental checkpoint is not triggered by this criterion, even if all pages in the buffer cache have been modified.

For more information, refer to [BUFFER_DIRTY_PAGE_LIMIT](../../en/part-02-administration-manual/10-server-property.md#5c88ba27554a8c6b).

<a id="c1e7baa7baa889da"></a>
### Changes to Cluster Communication Buffer Properties

CLUSTER_CM_BUFFER_COUNT has been deprecated, and the following properties have been added to configure the number of communication buffers for each dispatcher.

<a id="01114d221ba6e4be"></a>
| Property | Description |
| --- | --- |
| LOCKABLE_DISPATCHER_CM_BUFFER_COUNT | Specifies the number of communication buffers for the lockable dispatcher. |
| LOCKLESS_DISPATCHER_CM_BUFFER_COUNT | Specifies the number of communication buffers for the lockless dispatcher. |
| SYNC_DISPATCHER_CM_BUFFER_COUNT | Specifies the number of communication buffers for the synchronization dispatcher. |

The default value for each property is 1. These properties cannot be modified using ALTER SESSION or ALTER SYSTEM.

For more information, refer to [LOCKABLE_DISPATCHER_CM_BUFFER_COUNT](../../en/part-02-administration-manual/10-server-property.md#54f5ea2ce441327f), [LOCKLESS_DISPATCHER_CM_BUFFER_COUNT](../../en/part-02-administration-manual/10-server-property.md#eb9179b865f989bf), [SYNC_DISPATCHER_CM_BUFFER_COUNT](../../en/part-02-administration-manual/10-server-property.md#21af781f9dbcb62c).

<a id="88c097ccc65157e3"></a>
### Consolidation of Plan Cache Control Properties

MAXIMUM_FLANGE_COUNT has been deprecated, and the plan cache is now controlled solely by PLAN_CACHE_SIZE. PLAN_CACHE_SIZE specifies the amount of memory allocated to the plan cache in bytes. This value must not be interpreted as the number of SQL statements.

For more information, refer to [PLAN_CACHE_SIZE](../../en/part-02-administration-manual/10-server-property.md#47de4d307c34ef0c).

<a id="a913e5395c463433"></a>
### Online Modification of PLAN_CACHE_SIZE

PLAN_CACHE_SIZE can now be modified online without restarting the server. This property specifies the amount of memory allocated to the SQL execution plan cache. Session-level modifications are not allowed; only system-level modifications are permitted.

For more information, refer to [PLAN_CACHE_SIZE](../../en/part-02-administration-manual/10-server-property.md#47de4d307c34ef0c).

<a id="85178a301737bd2e"></a>
### Removal of REF_COUNT from V$SQL_CACHE

The REF_COUNT column has been removed from V$SQL_CACHE. This view provides statistics on shared SQL execution plans, including SQL text, the number of plans, plan size, and plan text. Monitoring queries that explicitly reference REF_COUNT must be updated to reflect the revised column list.

For more information, refer to [V$SQL_CACHE](../../en/part-02-administration-manual/9-database-information.md#19c53ba9251da235).

<a id="060fbeb4c264ae3c"></a>
### Default Value of AGING_PLAN_INTERVAL

The default value of AGING_PLAN_INTERVAL has changed from 0 to 3. The unit is seconds. SQL execution plans older than the specified interval become eligible for aging.

For more information, refer to [AGING_PLAN_INTERVAL](../../en/part-02-administration-manual/10-server-property.md#f172c22d22687c8a).

<a id="fb6e483dd3bf52c9"></a>
### Default Value of SESSION_MEMORY_INIT_SIZE

The default value of SESSION_MEMORY_INIT_SIZE has changed from 131072 (128 KB) to 524288 (512 KB). This property specifies the initial memory size allocated for a dedicated session.

For more information, refer to [SESSION_MEMORY_INIT_SIZE](../../en/part-02-administration-manual/10-server-property.md#375cd950ca0420e6).

<a id="625134b28f874470"></a>
### Relaxed TRANSACTION_TABLE_SIZE Constraints in Cluster Systems

The requirement for all cluster members to have the same TRANSACTION_TABLE_SIZE value has been removed. The database must be restarted to change the transaction table size of an individual member.

When reducing the configured value, it must be set to a value greater than the maximum slot identifier used by prepared transactions after restart recovery. Setting it to a value less than or equal to this maximum may cause the restart to fail.

For more information, refer to [TRANSACTION_TABLE_SIZE](../../en/part-02-administration-manual/10-server-property.md#c44799be03ce68e7).

<a id="96a26481e414e138"></a>
### Changes to Cluster Deadlock Detection

With the introduction of built-in cluster deadlock detection, the existing CLUSTER_DEADLOCK_TIMEOUT property has been deprecated.

<a id="b952ed0524c8bbfc"></a>
### Changes to Cluster Asynchronous Replica Configuration

Cluster replica updates have been improved so that async replica is used by default. If asynchronous replication is not supported in a given environment, the system handles this automatically. The existing CLUSTER_ASYNC_REPLICATION property has been deprecated.

<a id="8f13e612ffd87065"></a>
### Default Value of SHARED_MEMORY_STATIC_SIZE

The default value of the SHARED_MEMORY_STATIC_SIZE property has changed to 800M (838,860,800 bytes). This property specifies the size of the Shared Static Area (SSA) and cannot be modified using the ALTER SESSION or ALTER SYSTEM statements.

For more information, refer to [SHARED_MEMORY_STATIC_SIZE.](../../en/part-02-administration-manual/10-server-property.md#6bbbc914a0e83be3)

<a id="fc1b4e01a946fdfd"></a>
### Rename of INST_TABLE_PAGE_SIZE

The INST_TABLE_BLOCK_SIZE property has been renamed to INST_TABLE_PAGE_SIZE. The previous name remains supported as an alias. This property determines the page size of instant tables. If the fixed portion of an instant record exceeds the specified page size, a maximum record length error may occur.

For more information, refer to [INST_TABLE_PAGE_SIZE](../../en/part-02-administration-manual/10-server-property.md#b88cb19b3df8ec64).

<a id="02448475a7d941e9"></a>
### Separation of Cluster Commit Communication

The cluster commit protocol has been separated to use a dedicated dispatcher and queue. As a result, the existing CLUSTER_COMMIT_STREAM_ISOLATION property has been deprecated..

The operational status can be monitored through the V$CLUSTER_DISPATCHER view, which provides dispatcher types and send/receive statistics. The TYPE column includes a COMMIT entry. The list of cluster queues and their queued item counts can be viewed in V$CLUSTER_QUEUE.

For more information, refer to [V$CLUSTER_DISPATCHER](../../en/part-02-administration-manual/9-database-information.md#5db2ef79085d3387), [V$CLUSTER_QUEUE](../../en/part-02-administration-manual/9-database-information.md#6ebe93101755846e).

<a id="3f5b57c39c290b9b"></a>
### Changes to Control File Temporary File Configuration

The control file storage mechanism has been changed so that temporary files are no longer used. As a result, the CONTROL_FILE_TEMP_NAME property has been deprecated. This property was previously used to specify the temporary directory and file name for storing a copy of the control file.

For more information, refer to [CONTROL_FILE_TEMP_NAME](../../en/part-02-administration-manual/10-server-property.md#9a9c62d840ce7166).

<a id="ec515dc81569ebda"></a>
### Renaming Online DDL Properties

The names of properties related to online DDL have been changed as follows. The previous property names remain supported as aliases for backward compatibility.

<a id="2b755af1d3cf3483"></a>
| Previous Name | New Name | Description |
| --- | --- | --- |
| REBALANCE_BLOCK_READ_COUNT | ONLINE_DDL_BLOCK_READ_COUNT | Specifies the number of records to include in each block, the unit of remote transfer. |
| REBALANCE_SHARD_DIVISOR | ONLINE_DDL_SCAN_PARTITION | Specifies the number of shards to divide for synchronization during online DDL execution. |
| MAXIMUM_JOURNAL_REPLAY_COUNT | ONLINE_DDL_MAXIMUM_JOURNAL_REPLAY_COUNT | Specifies the maximum number of replay iterations for journal logs generated by DML operations. |
| ONLINE_JOURNAL_REPLAY_THRESHOLD | ONLINE_DDL_JOURNAL_REPLAY_THRESHOLD | Specifies the threshold for acquiring an EXCLUSIVE lock and transitioning to the final replay phase when the amount of remaining journal logs is small. |

For more information, refer to [ONLINE_DDL_BLOCK_READ_COUNT](../../en/part-02-administration-manual/10-server-property.md#01c6d9aec58015c6), [ONLINE_DDL_SCAN_PARTITION](../../en/part-02-administration-manual/10-server-property.md#10db0f046d22a3e2), [ONLINE_DDL_MAXIMUM_JOURNAL_REPLAY_COUNT](../../en/part-02-administration-manual/10-server-property.md#5d8871acc0f7c38f), [ONLINE_DDL_JOURNAL_REPLAY_THRESHOLD](../../en/part-02-administration-manual/10-server-property.md#6d34d4485d097e76).

<a id="eae9af19832f5f7c"></a>
## SQL and PSM

<a id="58320e1ebdaa38f5"></a>
### Restriction on Concurrent Execution of ALTER INDEX COALESCE

ALTER INDEX COALESCE can no longer be executed concurrently with other ALTER statements. If administrative tasks were previously executed concurrently in version 22c.1, their execution order must be adjusted.

COALESCE reclaims space by merging adjacent index leaf pages. Concurrent execution with DML operations continues to be supported as before. This restriction applies only to concurrent execution with other ALTER statements.

For more information, refer to [ALTER INDEX name COALESCE](../../en/part-03-sql-manual/18-sql-references-a-b.md#5333ab1d309d9a83).

<a id="9a17c1746ce49ec1"></a>
### Removal of the ADD CONSTRAINT ON SCHEMA Privilege

The ADD CONSTRAINT ON SCHEMA privilege has been removed. Table owners can add constraints using the ALTER ON TABLE privilege, which is automatically granted when CREATE TABLE is executed. Non-owners must have either the ALTER ON TABLE privilege on the target table or the ALTER TABLE ON SCHEMA privilege.

The owner of an added constraint is the table owner.

For more information, refer to [ALTER TABLE name ADD CONSTRAINT](../../en/part-03-sql-manual/18-sql-references-a-b.md#35d842d05c006ac4).

<a id="80c25072d7cd1f90"></a>
### Default Schema Path Change for New Users

PUBLIC has been excluded from the default user schema path applied when a user is created using the CREATE USER statement. The default search path now includes only the user's own schema. To use the same search path as in version 22c.1 and earlier, PUBLIC must be explicitly specified after the user's schema.

```
ALTER USER u1 SCHEMA PATH (u1, public);
```

Object references that omit the schema name are resolved based on the schema path. However, the default schema path for users created with the WITHOUT SCHEMA option is set to PUBLIC.

For more information, refer to [Specifying a Schema in CREATE USER](../../en/part-03-sql-manual/19-sql-references-c-g.md#6a68b7470555f963) and [Changing the Schema Path](../../en/part-03-sql-manual/13-sql-objects.md#99f767e717d501b2).

<a id="a94f87d141368403"></a>
### Renaming the Shard Divisor Option in Online DDL

The shard divisor option used in online DDL has been renamed to scan partition. Existing DDL scripts must be updated to use the current syntax, SCAN PARTITION integer. This option specifies the number of partitions into which shards are divided for relocation and synchronization. If omitted, the value of ONLINE_DDL_SCAN_PARTITION is used.  
The DDL statements affected are as follows.

- [ALTER DATABASE MOVE SHARD](../../en/part-03-sql-manual/18-sql-references-a-b.md#ddb148eaa7b01843)
- [ALTER DATABASE REBALANCE](../../en/part-03-sql-manual/18-sql-references-a-b.md#eba0a85e4ceddd6e)
- [ALTER DATABASE REBALANCE EXCLUDE CLUSTER GROUP](../../en/part-03-sql-manual/18-sql-references-a-b.md#06645397a8a0d575)
- [ALTER DATABASE SYNCHRONIZE](../../en/part-03-sql-manual/18-sql-references-a-b.md#8e0788c3012778c5)
- [ALTER TABLE name MOVE SHARD](../../en/part-03-sql-manual/18-sql-references-a-b.md#b53aef713ebb21be)
- [ALTER TABLE name REBALANCE](../../en/part-03-sql-manual/18-sql-references-a-b.md#f207258645781242)
- [ALTER TABLE name REBALANCE EXCLUDE CLUSTER GROUP cluster_group_list](../../en/part-03-sql-manual/18-sql-references-a-b.md#af45593c0739dbf2)
- [ALTER TABLE name SYNCHRONIZE](../../en/part-03-sql-manual/18-sql-references-a-b.md#bc55498003b53106)

<a id="fa0dc8c225a9a2ce"></a>
### Removal of MINSIZE Support in STORAGE

MINSIZE is no longer supported in the STORAGE clause of the following DDL statements. When upgrading existing DDL scripts, this option must be removed.  
The supported segment attributes for tables are INITIAL, NEXT, and MAXSIZE, while those for indexes are INITIAL and NEXT.  
The affected DDL statements are as follows.

- [CREATE TABLE](../../en/part-03-sql-manual/19-sql-references-c-g.md#47f3ce328094503e)
- [CREATE TABLE AS SELECT](../../en/part-03-sql-manual/19-sql-references-c-g.md#13b906a980351a1f)
- [CREATE INDEX](../../en/part-03-sql-manual/19-sql-references-c-g.md#c758c010adf913ce)
- [ALTER INDEX name STORAGE](../../en/part-03-sql-manual/18-sql-references-a-b.md#22d2f0569f8a174c)
- [ALTER INDEX name REBUILD](../../en/part-03-sql-manual/18-sql-references-a-b.md#2c9ae90a7a32ddcf)
- [ALTER TABLE name ADD GLOBAL SECONDARY INDEX](../../en/part-03-sql-manual/18-sql-references-a-b.md#c0be2a6bcfa14f9c)
- [ALTER TABLE name ALTER GLOBAL SECONDARY INDEX](../../en/part-03-sql-manual/18-sql-references-a-b.md#0a0bd7ac1ecae05e)
- [ALTER TABLE name ALTER GLOBAL SECONDARY INDEX REBUILD](../../en/part-03-sql-manual/18-sql-references-a-b.md#1e71f92616f9896b)

<a id="f3ddc9b39709da5f"></a>
### Removal of MAXSIZE Support in Index STORAGE

MAXSIZE is no longer supported in the STORAGE clause of DDL statements. Accordingly, this option must be removed from existing scripts that create, modify, or rebuild indexes and global secondary indexes.  
The supported segment attributes are INITIAL and NEXT.  
The affected DDL statements are as follows.

- [CREATE INDEX](../../en/part-03-sql-manual/19-sql-references-c-g.md#c758c010adf913ce)
- [ALTER INDEX name STORAGE](../../en/part-03-sql-manual/18-sql-references-a-b.md#22d2f0569f8a174c)
- [ALTER INDEX name REBUILD](../../en/part-03-sql-manual/18-sql-references-a-b.md#2c9ae90a7a32ddcf)
- [ALTER TABLE name ADD GLOBAL SECONDARY INDEX](../../en/part-03-sql-manual/18-sql-references-a-b.md#c0be2a6bcfa14f9c)
- [ALTER TABLE name ALTER GLOBAL SECONDARY INDEX](../../en/part-03-sql-manual/18-sql-references-a-b.md#0a0bd7ac1ecae05e)
- [ALTER TABLE name ALTER GLOBAL SECONDARY INDEX REBUILD](../../en/part-03-sql-manual/18-sql-references-a-b.md#1e71f92616f9896b)

<a id="9e961b75fc66c76d"></a>
### Restriction on Concurrent Execution of GSI COALESCE

The ALTER TABLE ALTER GLOBAL SECONDARY INDEX COALESCE statement can no longer be executed concurrently with other ALTER statements. Accordingly, if administrative tasks were previously executed concurrently in version 22c.1, their execution order must be adjusted.

This statement performs a COALESCE operation on the global secondary index of the specified table to eliminate index fragmentation. The target table name must be specified when executing this operation. The complete syntax is ALTER TABLE name ALTER GLOBAL SECONDARY INDEX COALESCE.

For more information, refer to [ALTER TABLE name ALTER GLOBAL SECONDARY INDEX COALESCE](../../en/part-03-sql-manual/18-sql-references-a-b.md#91641d53f6bfbfad).

<a id="5c0bceaa9726af42"></a>
### Changes to Built-in Package Installation

The installation method for some built-in packages provided in version 22c.1 and earlier has changed. SQL scripts are now provided so that users can install the required packages manually.  
To continue using packages from previous versions, the SQL scripts for the required packages must be installed.  
Each installation file is located in $GOLDILOCKS_HOME/admin/packages/. Connect to gsql with SYSDBA privileges and execute the script using the --import option.

<a id="84957e07786ff25b"></a>
| Package | Installation File |
| --- | --- |
| DBMS_LOCK | DBMS_LOCK.sql |
| DBMS_OUTPUT | DBMS_OUTPUT.sql |
| DBMS_SQL | DBMS_SQL.sql |
| DBMS_STANDARD | DBMS_STANDARD.sql |

For more information, refer to [Installing DBMS_LOCK](../../en/part-04-sql-psm-manual/32-built-in-package.md#15eb7e94f3ee7e90), [Installing DBMS_OUTPUT](../../en/part-04-sql-psm-manual/32-built-in-package.md#6f9299d4fb99d36c), [Installing DBMS_SQL](../../en/part-04-sql-psm-manual/32-built-in-package.md#ebc6633eb6dd88ed), and [Installing DBMS_STANDARD](../../en/part-04-sql-psm-manual/32-built-in-package.md#4c82915a169b5813).

<a id="8da79523f7d7161d"></a>
## API and Development Environment

<a id="c4c33f3600dfa108"></a>
### Renaming the ODBC ALTERNATE_LOCATOR Connection Attribute

The ODBC connection attribute has been renamed from ALTERNATE_LOCATORS to ALTERNATE_LOCATOR. This attribute specifies a locator that provides alternative connection information when the glocator does not respond.  
If the existing configuration is used, the attribute name in the locator DSN section of the odbc.ini file must be changed to the following format: ALTERNATE_LOCATOR=HOST=address:PORT=port

For more information, refer to [ODBC: locator DSN Keyword](../../en/part-05-developer-manual/34-odbc.md#790c17a52a36b768).

<a id="8a3384ec2137726e"></a>
### Separation of Field Roles in SQL_LONG_VARIABLE_LENGTH_STRUCT for ODBC

The field layout of SQL_LONG_VARIABLE_LENGTH_STRUCT, which is used with non-standard ODBC data types, has been changed. buf_len specifies the capacity of the arr buffer, while len specifies the actual data length. Both values are expressed in bytes.  
This structure is used with SQL_C_LONGVARCHAR and SQL_C_LONGVARBINARY. The application must allocate a buffer, set arr and buf_len, populate the buffer with input data, and then set len to the actual data length before binding.

For more information, refer to [ODBC: SQL_C_LONGVARCHAR Binding Example](../../en/part-05-developer-manual/34-odbc.md#f24dc75cb4fe4e48).

<a id="e2a6d2fcd2bef684"></a>
### Renaming the JDBC ALTERNATE_LOCATOR Connection Property

The JDBC connection property ALTERNATE_LOCATORS has been renamed to ALTERNATE_LOCATOR. When configuring JDBC properties, the lowercase form alternate_locator must be used, and the address of the alternative glocator must be specified in IP:PORT format.  
For example, the property can be set in the Properties object passed when establishing a connection as follows: prop.setProperty("alternate_locator", "127.0.0.1:42582");

For more information, refer to [JDBC: Example of Setting the Locator Property](../../en/part-05-developer-manual/35-jdbc.md#15bd6d27a31c9899).

<a id="2bbd6ad837d7556b"></a>
### Renaming the Embedded SQL GET CLUSTER_GROUP_ID Statement

The Embedded SQL statement GET GROUPID has been renamed to GET CLUSTER_GROUP_ID. In a cluster environment that uses a global connection, the group ID of a target SQL statement can be obtained by specifying the target SQL statement after EXEC SQL GET CLUSTER_GROUP_ID INTO :group_id.  
The target SQL statement must be a DELETE, INSERT, SELECT, or UPDATE statement on a table with a shard key defined. The :group_id variable must use a signed numeric type.  
The target SQL statement is not actually executed; instead, it is cached in a prepared state. An invalid ID value of -1 may be returned.

For more information, refer to [Embedded SQL: EXEC SQL GET CLUSTER_GROUP_ID INTO](../../en/part-05-developer-manual/36-embedded-sql.md#32e80bf55f9922cf).

<a id="215376910f5691d7"></a>
### Separation of Field Roles in the Embedded SQL LONG VARCHAR Structure

The field layout of SQL_LONG_VARIABLE_LENGTH_STRUCT, which represents LONG VARCHAR data in Embedded SQL, has changed. The buf_len field specifies the capacity of the arr buffer, while the len field specifies the actual data length. Both values are measured in bytes.  
The application must allocate memory for arr and set buf_len, then set len to the actual length of the data. The application is responsible for freeing the allocated memory after use.

For more information, refer to [Embedded SQL: LONG VARCHAR](../../en/part-05-developer-manual/36-embedded-sql.md#62ea82597d663608).

<a id="60377b08a7020abd"></a>
### Changes to Negative Length Error Handling for Embedded SQL VARCHAR and VARBINARY

Changes to Negative Length Error Handling for Embedded SQL VARCHAR and VARBINARY  
When an Embedded SQL VARCHAR or VARBINARY variable is used as an IN or IN_OUT parameter, an error is now raised if its len value is negative. Therefore, data must be stored in arr before input, and len must be set to the exact length of the actual data.  
In the manual examples, strlen(varstr.arr) is used to set the length of string data, while the number of bytes copied is assigned to len for binary data.

For more information, refer to Embedded SQL: [VARCHAR Constraints](../../en/part-05-developer-manual/36-embedded-sql.md#f7321a454bf31b88) and [VARBINARY Constraints](../../en/part-05-developer-manual/36-embedded-sql.md#712ef93eee74ddb8).

<a id="45c6cbf3abeb4a20"></a>
### Changes to PyDBC Python 3 Build and Packaging

The PyDBC Python 3 package now uses a pyproject.toml-based build system and supports wheel and sdist packaging.  
PyDBC is a C extension module that uses the GOLDILOCKS ODBC library, gdlcs. On Linux, the package can be installed by running *python3 -m pip install .* in the *$GOLDILOCKS_HOME/app_dev/pygoldilocks/ver3* directory. The major and minor versions of Python used for installation must match those used to run PyDBC.

For more information, refer to [PyDBC: Python 3 Installation](../../en/part-05-developer-manual/38-pydbc.md#f9abda95d2050263).

<a id="9395d3288782cbe5"></a>
### Clarification of the Unsupported Value of cursor.lastrowid in PyDBC

The cursor.lastrowid attribute in PyDBC is not supported and always returns None. Therefore, the identifier of an inserted row cannot be retrieved using this attribute.

For more information, refer to [PyDBC: Cursor](../../en/part-05-developer-manual/38-pydbc.md#dea7bcb0f7cd7cf0).

<a id="bad22ced9f91b70e"></a>
### Changes to Time Zone Type Return Behavior in PyDBC Python 3

In PyDBC Python 3, the TIME WITH TIME ZONE and TIMESTAMP WITH TIME ZONE data types are now returned as timezone-aware objects that preserve the UTC offset. The corresponding Python types are datetime.time and datetime.datetime, respectively.

For more information, refer to [PyDBC: SQL Value Conversion in Python 3](../../en/part-05-developer-manual/38-pydbc.md#8b42ebe3114e223a).

<a id="0446061abb4f558d"></a>
### Time Zone Types Returned as Strings in PyDBC Python 2

In PyDBC Python 2, the TIME WITH TIME ZONE and TIMESTAMP WITH TIME ZONE data types are returned as strings. This differs from Python 3, which returns these types as datetime.time and datetime.datetime objects, respectively. Therefore, code that supports both Python versions must handle the return types differently.

For more information, refer to [PyDBC: SQL Value Conversion in Python 2](../../en/part-05-developer-manual/38-pydbc.md#72a2be5a4469664f).

<a id="b1b8e59fde1b4805"></a>
### Improved Fractional Second Conversion for PyDBC TIME and TIMESTAMP Types

PyDBC has improved the handling of fractional second and microsecond conversions for the TIME and TIMESTAMP data types. These SQL types are returned as datetime.time and datetime.datetime objects in Python, respectively. The fractional second precision for both SQL types ranges from 0 to 6 digits, with a default precision of 6 digits.

For more information, refer to PyDBC: [SQL Value Conversion](../../en/part-05-developer-manual/38-pydbc.md#59b8351c5459858c), [TIME Precision](../../en/part-03-sql-manual/16-built-in-data-type-references.md#f262e5ff896641a8), and [TIMESTAMP Precision](../../en/part-03-sql-manual/16-built-in-data-type-references.md#75f198ffb01a4af7).

<a id="671b078b370ff5a7"></a>
### Improved Decimal Precision and Scale Handling and Restrictions on Non-Finite Values in PyDBC

PyDBC has improved the handling of precision and scale for the NUMBER, NUMERIC, and DECIMAL data types. Decimal values, such as NaN and Infinity, are not supported. PyDBC passes Python decimal input values to ODBC as SQL_NUMERIC structures and returns retrieved SQL_NUMERIC values as decimal.Decimal objects.

For more information, refer to PyDBC: [Parameter Passing](../../en/part-05-developer-manual/38-pydbc.md#b2cb2394afb1fa54) and [SQL Value Conversion](../../en/part-05-developer-manual/38-pydbc.md#59b8351c5459858c).

<a id="5145eb7e277e07cb"></a>
### SQLAlchemy 1.4 and 2.0 Support

SQLAlchemy versions 1.4 and 2.0 are supported. To use the GOLDILOCKS dialect, Python 3.8 or later, alembic, and the pygoldilocks package are required. After installing the dialect, connect by passing a URL in the format goldilocks://username:password@host:port to the create_engine() function.

For more information, refer to [SQLAlchemy: Requirements](../../en/part-05-developer-manual/40-sqlalchemy.md#963ac5e4906f5e4a).

<a id="56e36d5c03b02199"></a>
### Hibernate 6, 7, and 8 Support

Hibernate versions 6, 7, and 8 are supported.

For more information, refer to [Hibernate: Interworking with GoldilocksDialect Class](../../en/part-05-developer-manual/41-hibernate.md#28c3c811326bb2ee).

<a id="b530140de1f78c40"></a>
## Utility

<a id="55ed39d00a0a2b74"></a>
### Deprecation of the directio-size Option in gloader/gloadernet

The --directio-size option has been deprecated. Check whether this option is used in existing execution commands and scripts.

<a id="09aaf6ced67439d3"></a>
### redo_log File Type Name in gdump

The log file type name in gdump has been changed to redo_log. The file type is specified before the path of the file to be dumped. Use redo_log to output online or archived redo log files in text format.

For more information, refer to [redo_log File Type Name](../../en/part-06-utility-manual/46-gdump.md#3f2ffbd9ce3d5b86) in gdump.

<a id="cc9e97e5ed31680f"></a>
### datafile File Type Name in gdump

The data file type name in gdump has been changed to datafile. When dumping a data file, specify it in the format gdump datafile file path. The existing options are still available: --header outputs header information, while --number and --fetch specify the starting page number and the number of pages to output, respectively.

For more information, refer to [datafile File Type Name in gdump](../../en/part-06-utility-manual/46-gdump.md#3f2ffbd9ce3d5b86).

<a id="ea1a00ff82512568"></a>
### ALTERNATE_LOCATOR Configuration Property Name in glocator

The glocator configuration property name has been changed from ALTERNATE_LOCATORS to ALTERNATE_LOCATOR. Specify the name of the peer locator used for replication, and define HOST and PORT in the corresponding name section of the same configuration file.

For more information, refer to [ALTERNATE_LOCATOR Configuration Property Name](../../en/part-06-utility-manual/51-glocator.md#3c94efd1ba6aa60b) in glocator.

<a id="f784c6471fd4f230"></a>
### glocator Replication Configuration

The glocator configuration has changed from a multi-instance configuration to a replication configuration. The two glocator instances are classified as master and sub (substitute) according to their startup order. Use the --sync option to connect the sub instance, which starts later, to the master instance, which starts first. During synchronization, the data from both glocator instances is merged. If duplicate entries have different values, the most recently updated value overwrites the other.

For more information, refer to glocator [Replication Configuration](../../en/part-06-utility-manual/51-glocator.md#c043ba4461eaa7aa).

<a id="29a32ea27bf18a2c"></a>
### Removal of the Argument from the glocator sync Option

The argument previously specified for the --sync option in glocator has been removed. glocator is now started using the glocator --start --sync command. The ALTERNATE_LOCATOR property must be configured in the configuration file in advance.

For more information, refer to [Removal of the Argument from the glocator sync Option](../../en/part-06-utility-manual/51-glocator.md#7d9d648f19eea72e).

<a id="822fd99d1ee7558c"></a>
### ALTERNATE_LOCATOR Configuration Property Name in gagent

The gagent configuration property name has been changed from ALTERNATE_LOCATORS to ALTERNATE_LOCATOR. Specify the name of the alternate locator in the [AGENT] section, and define HOST and PORT in the corresponding name section.

For more information, refer to [ALTERNATE_LOCATOR Configuration Property Name](../../en/part-06-utility-manual/52-gagent.md#bb1e499f25842748) in gagent.

---

[← 2. New Features and Enhancements](2-new-features-and-enhancements.md) · [Table of contents](README.md)

<sub>Copyright © 2010 SUNJESOFT Inc. All rights reserved.</sub>
