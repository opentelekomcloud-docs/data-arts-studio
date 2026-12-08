:original_name: dataartsstudio_02_0087.html

.. _dataartsstudio_02_0087:

Viewing Job Details
===================

Function
--------

This API is used to view job details.

URI
---

-  URI format

   GET /v1/{project_id}/jobs/{job_name}

-  Parameter description

   +------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------+
   | Parameter  | Mandatory | Type   | Description                                                                                                           |
   +============+===========+========+=======================================================================================================================+
   | project_id | Yes       | String | Project ID. For details about how to obtain a project ID, see :ref:`Project ID and Account ID <projectid_accountid>`. |
   +------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------+
   | job_name   | Yes       | String | Job name.                                                                                                             |
   +------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------+

   .. table:: **Table 1** Query parameters

      +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter       | Mandatory       | Type            | Description                                                                                                                                                                |
      +=================+=================+=================+============================================================================================================================================================================+
      | version         | No              | Integer         | Job version number. If this parameter is specified, jobs of the specified version are queried. If this parameter is not specified, jobs of the latest version are queried. |
      +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | dependencies    | No              | Boolean         | Whether to return the downstream jobs that depend on the current job. Only the first layer is returned.                                                                    |
      |                 |                 |                 |                                                                                                                                                                            |
      |                 |                 |                 | -  **true**: Names of those downstream jobs are returned.                                                                                                                  |
      |                 |                 |                 | -  **false**: Names of those downstream jobs are not returned.                                                                                                             |
      |                 |                 |                 |                                                                                                                                                                            |
      |                 |                 |                 | Default value: **false**                                                                                                                                                   |
      +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Request Parameters
------------------

.. table:: **Table 2** Request header parameter

   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                            |
   +=================+=================+=================+========================================================================================================================+
   | workspace       | No              | String          | Workspace ID.                                                                                                          |
   |                 |                 |                 |                                                                                                                        |
   |                 |                 |                 | -  If this parameter is not set, data in the **default** workspace is queried by default.                              |
   |                 |                 |                 | -  To query data in other workspaces, this header must be carried.                                                     |
   |                 |                 |                 |                                                                                                                        |
   |                 |                 |                 |    .. note::                                                                                                           |
   |                 |                 |                 |                                                                                                                        |
   |                 |                 |                 |       -  You need to specify a workspace for multiple DataArts Studio instances.                                       |
   |                 |                 |                 |       -  This parameter is mandatory if no default workspace is available. If you do not set it, an error is reported. |
   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

.. table:: **Table 3** Parameters

   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter         | Mandatory       | Type                       | Description                                                                                                                                                                                       |
   +===================+=================+============================+===================================================================================================================================================================================================+
   | name              | Yes             | String                     | Job name. The name contains a maximum of 128 characters, including only letters, digits, hyphens (-), underscores (_), and periods (.). The job name must be unique.                              |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | nodes             | Yes             | List<Node>                 | Node definition. For details, see :ref:`Table 4 <dataartsstudio_02_0087__en-us_topic_0181281297_table7546519115018>`.                                                                             |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | schedule          | Yes             | Schedule data structure    | Scheduling configuration. For details, see :ref:`Table 5 <dataartsstudio_02_0087__en-us_topic_0181281297_table198249719224>`.                                                                     |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | params            | No              | List<Param>                | Job parameter definition. For details, see :ref:`Table 6 <dataartsstudio_02_0087__en-us_topic_0181281297_table17607038193316>`.                                                                   |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | directory         | No              | String                     | Path of a job in the directory tree. If the directory of the path does not exist during job creation, a directory is automatically created in the root directory **/**, for example, **/dir/a/**. |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | processType       | Yes             | String                     | Job type.                                                                                                                                                                                         |
   |                   |                 |                            |                                                                                                                                                                                                   |
   |                   |                 |                            | -  **REAL_TIME**: real-time processing                                                                                                                                                            |
   |                   |                 |                            | -  **BATCH**: batch processing                                                                                                                                                                    |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | id                | No              | Long                       | Job ID This parameter is required for querying jobs.                                                                                                                                              |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | createTime        | No              | Long                       | Job creation time                                                                                                                                                                                 |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | downstreamJobs    | No              | String                     | Name of the downstream job that depends on the current job. This parameter is returned when the query parameter **dependencies** is set to **true**.                                              |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | lastUpdateUser    | No              | String                     | User who last updated the job                                                                                                                                                                     |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | logPath           | No              | String                     | OBS path for storing job run logs                                                                                                                                                                 |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | basicConfig       | No              | BasicConfig data structure | Basic job information. For details, see :ref:`Table 28 <dataartsstudio_02_0087__en-us_topic_0181281297_table16144647194817>`.                                                                     |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | description       | No              | String                     | Job description                                                                                                                                                                                   |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | cleanoverdueDays  | No              | integer                    | Maximum timeout duration of the job                                                                                                                                                               |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | cleanWaitingJob   | No              | String                     | Whether to clear waiting jobs                                                                                                                                                                     |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | emptyRunningJob   | No              | String                     | Whether to enable dry run                                                                                                                                                                         |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | version           | No              | String                     | Job version                                                                                                                                                                                       |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | singleNodeJobFlag | No              | Boolean                    | Whether the job is a single-task job. The default value is **false**.                                                                                                                             |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | singleNodeJobType | No              | String                     | Single-task job type. If the job type is **BATCH**, the following values are available for this parameter:                                                                                        |
   |                   |                 |                            |                                                                                                                                                                                                   |
   |                   |                 |                            | -  DLISQL (com.cloud.datacraft.activity.DLISQL)                                                                                                                                                   |
   |                   |                 |                            | -  DWSSQL (com.cloud.datacraft.processactivity.ExecuteDWSJob)                                                                                                                                     |
   |                   |                 |                            | -  HiveSQL (com.cloud.datacraft.processactivity.ExecuteHiveJob)                                                                                                                                   |
   |                   |                 |                            | -  SparkSQL (com.cloud.datacraft.activity.ExecuteSparkSQL)                                                                                                                                        |
   |                   |                 |                            | -  RDSSQL (com.cloud.datacraft.activity.ExecuteQuery)                                                                                                                                             |
   |                   |                 |                            |                                                                                                                                                                                                   |
   |                   |                 |                            | If the job type is **REAL_TIME**, the following values are available for this parameter:                                                                                                          |
   |                   |                 |                            |                                                                                                                                                                                                   |
   |                   |                 |                            | -  FlinkSQL (com.cloud.datacraft.activity.MRSFlinkJob.SQL)                                                                                                                                        |
   |                   |                 |                            | -  FlinkJar (com.cloud.datacraft.activity.MRSFlinkJob.JAR)                                                                                                                                        |
   |                   |                 |                            | -  DLISpark (com.cloud.datacraft.activity.DLISpark)                                                                                                                                               |
   +-------------------+-----------------+----------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table7546519115018:

.. table:: **Table 4** Node data structure description

   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter        | Mandatory       | Type                    | Description                                                                                                                                                                                                                                                             |
   +==================+=================+=========================+=========================================================================================================================================================================================================================================================================+
   | name             | Yes             | String                  | Node name. The name contains a maximum of 128 characters, including only letters, digits, hyphens (-), underscores (_), and periods (.). Names of the nodes in a job must be unique.                                                                                    |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | type             | Yes             | String                  | Node type. The options are as follows:                                                                                                                                                                                                                                  |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | -  **Hive SQL**: Runs Hive SQL scripts.                                                                                                                                                                                                                                 |
   |                  |                 |                         | -  **Spark SQL**: Runs Spark SQL scripts.                                                                                                                                                                                                                               |
   |                  |                 |                         | -  **DWS SQL**: Runs DWS SQL scripts.                                                                                                                                                                                                                                   |
   |                  |                 |                         | -  **DLI SQL**: Runs DLI SQL scripts.                                                                                                                                                                                                                                   |
   |                  |                 |                         | -  **Shell**: Runs shell SQL scripts.                                                                                                                                                                                                                                   |
   |                  |                 |                         | -  **CDM Job**: Runs CDM jobs.                                                                                                                                                                                                                                          |
   |                  |                 |                         | -  **CloudTableManager**: Manages CloudTable tables, including creating and deleting tables.                                                                                                                                                                            |
   |                  |                 |                         | -  **OBS Manager**: Manages OBS paths, including creating and deleting paths.                                                                                                                                                                                           |
   |                  |                 |                         | -  **RestClient**: Sends REST API requests.                                                                                                                                                                                                                             |
   |                  |                 |                         | -  **SMN**: Sends short messages or emails.                                                                                                                                                                                                                             |
   |                  |                 |                         | -  **MRS Spark**: Runs Spark jobs of MRS.                                                                                                                                                                                                                               |
   |                  |                 |                         | -  **MapReduce**: Runs MapReduce jobs of MRS.                                                                                                                                                                                                                           |
   |                  |                 |                         | -  **MRSFlinkJob**: Runs FlinkJob jobs of MRS.                                                                                                                                                                                                                          |
   |                  |                 |                         | -  **MRS HetuEngine**: Runs HetuEngine jobs of MRS.                                                                                                                                                                                                                     |
   |                  |                 |                         | -  **DLI Spark**: Runs Spark jobs of DLF.                                                                                                                                                                                                                               |
   |                  |                 |                         | -  **RDSSQL**: Transfers SQL statements to RDS for execution.                                                                                                                                                                                                           |
   |                  |                 |                         | -  **Dummy**: job with no node                                                                                                                                                                                                                                          |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | location         | Yes             | Location data structure | Location of a node on the job canvas. For details, see :ref:`Table 7 <dataartsstudio_02_0087__en-us_topic_0181281297_table73508564230>`.                                                                                                                                |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | preNodeName      | No              | List<String>            | Name of the previous node on which the current node depends.                                                                                                                                                                                                            |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | conditions       | No              | List<Condition>         | Node execution condition. Whether the node is executed or not depends on the calculation result of the EL expression saved in the expression field of condition. For details, see :ref:`Table 8 <dataartsstudio_02_0087__en-us_topic_0181281297_table205031722162010>`. |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | properties       | Yes             | List<Property>          | Node properties. For details, see :ref:`Table 14 <dataartsstudio_02_0087__table061012912>`.                                                                                                                                                                             |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | Each type of node has its own property definition.                                                                                                                                                                                                                      |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | -  Hive SQL: For details, see :ref:`Table 15 <dataartsstudio_02_0087__en-us_topic_0181281297_table14737514253>`.                                                                                                                                                        |
   |                  |                 |                         | -  Spark SQL: For details, see :ref:`Table 16 <dataartsstudio_02_0087__en-us_topic_0181281297_table995945865013>`.                                                                                                                                                      |
   |                  |                 |                         | -  DWS SQL: For details, see :ref:`Table 17 <dataartsstudio_02_0087__en-us_topic_0181281297_table1844592865117>`.                                                                                                                                                       |
   |                  |                 |                         | -  DLI SQL: For details, see :ref:`Table 18 <dataartsstudio_02_0087__en-us_topic_0181281297_table138307819914>`.                                                                                                                                                        |
   |                  |                 |                         | -  Shell: For details, see :ref:`Table 19 <dataartsstudio_02_0087__en-us_topic_0181281297_table16564191412525>`.                                                                                                                                                        |
   |                  |                 |                         | -  CDM Job: For details, see :ref:`Table 20 <dataartsstudio_02_0087__en-us_topic_0181281297_table10670192261712>`.                                                                                                                                                      |
   |                  |                 |                         | -  CloudTableManager: For details, see :ref:`Table 21 <dataartsstudio_02_0087__en-us_topic_0181281297_table7791124293>`.                                                                                                                                                |
   |                  |                 |                         | -  OBSManager: For details, see :ref:`Table 22 <dataartsstudio_02_0087__en-us_topic_0181281297_table1782016134516>`.                                                                                                                                                    |
   |                  |                 |                         | -  RESTAPI: For details, see :ref:`Table 23 <dataartsstudio_02_0087__en-us_topic_0181281297_table151457044312>`.                                                                                                                                                        |
   |                  |                 |                         | -  SMN: For details, see :ref:`Table 24 <dataartsstudio_02_0087__en-us_topic_0181281297_table7529228184419>`.                                                                                                                                                           |
   |                  |                 |                         | -  MRS Spark: For details, see :ref:`Table 25 <dataartsstudio_02_0087__en-us_topic_0181281297_table10382111314287>`.                                                                                                                                                    |
   |                  |                 |                         | -  MapReduce: For details, see :ref:`Table 26 <dataartsstudio_02_0087__en-us_topic_0181281297_table8665818509>`.                                                                                                                                                        |
   |                  |                 |                         | -  DLI Spark: For details, see :ref:`Table 27 <dataartsstudio_02_0087__en-us_topic_0181281297_table05441421115>`.                                                                                                                                                       |
   |                  |                 |                         | -  MRS Flink: For details, see :ref:`Table 29 <dataartsstudio_02_0087__table5651646154916>`.                                                                                                                                                                            |
   |                  |                 |                         | -  MRS HetuEngine: For details, see :ref:`Table 30 <dataartsstudio_02_0087__table17290145314509>`.                                                                                                                                                                      |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | pollingInterval  | No              | Int                     | Interval at which node running results are checked.                                                                                                                                                                                                                     |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | Unit: second; value range: 1 to 60                                                                                                                                                                                                                                      |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | Default value: **10**                                                                                                                                                                                                                                                   |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | execTimeOutRetry | No              | String                  | Whether to retry a node upon timeout. The default value is **false**.                                                                                                                                                                                                   |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | maxExecutionTime | No              | Int                     | Maximum execution time of a node. If a node is not executed within the maximum execution time, the node is set to the failed state.                                                                                                                                     |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | Unit: minute; value range: 5 to 1440                                                                                                                                                                                                                                    |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | Default value: **60**                                                                                                                                                                                                                                                   |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | retryTimes       | No              | Int                     | Number of the node retries. The value ranges from 0 to 5. **0** indicates no retry.                                                                                                                                                                                     |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | Default value: **0**                                                                                                                                                                                                                                                    |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | retryInterval    | No              | Int                     | Interval at which a retry is performed upon a failure. The value ranges from 5 to 120.                                                                                                                                                                                  |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | Unit: second                                                                                                                                                                                                                                                            |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | Default value: **120**                                                                                                                                                                                                                                                  |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | failPolicy       | No              | String                  | Node failure policy.                                                                                                                                                                                                                                                    |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | -  **FAIL**: Terminate the execution of the current job.                                                                                                                                                                                                                |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | -  **IGNORE**: Continue to execute the next node.                                                                                                                                                                                                                       |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | -  **SUSPEND**: Suspend the execution of the current job.                                                                                                                                                                                                               |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         | -  **FAIL_CHILD**: Terminate the execution of the subsequent node.                                                                                                                                                                                                      |
   |                  |                 |                         |                                                                                                                                                                                                                                                                         |
   |                  |                 |                         |    The default value is **FAIL**.                                                                                                                                                                                                                                       |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | eventTrigger     | No              | Event data structure    | Event trigger for the real-time job node. For details, see :ref:`Table 11 <dataartsstudio_02_0087__en-us_topic_0181281297_table94593714373>`.                                                                                                                           |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | cronTrigger      | No              | Cron data structure     | Cron trigger for the real-time job node. For details, see :ref:`Table 9 <dataartsstudio_02_0087__en-us_topic_0181281297_table1273411423211>`.                                                                                                                           |
   +------------------+-----------------+-------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table198249719224:

.. table:: **Table 5** Schedule data structure description

   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                                                                            |
   +=================+=================+=================+========================================================================================================================================================================================+
   | type            | Yes             | String          | Scheduling type.                                                                                                                                                                       |
   |                 |                 |                 |                                                                                                                                                                                        |
   |                 |                 |                 | -  **EXECUTE_ONCE**: The job runs immediately and runs only once.                                                                                                                      |
   |                 |                 |                 | -  **CRON**: The job runs periodically.                                                                                                                                                |
   |                 |                 |                 | -  **EVENT**: The job is triggered by events.                                                                                                                                          |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | cron            | No              | Data structure  | When **type** is set to **CRON**, configure the scheduling frequency and start time. For details, see :ref:`Table 10 <dataartsstudio_02_0087__table13296440165119>`.                   |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | event           | No              | Data structure  | When **type** is set to **EVENT**, configure information such as the event source. For details, see :ref:`Table 11 <dataartsstudio_02_0087__en-us_topic_0181281297_table94593714373>`. |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table17607038193316:

.. table:: **Table 6** Param data structure description

   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                     |
   +=================+=================+=================+=================================================================================================================================+
   | name            | Yes             | String          | Parameter name. It contains only letters, digits, hyphens (-), and underscores (_), and can contain no more than 64 characters. |
   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------+
   | value           | Yes             | String          | Value of the parameter. It cannot exceed 1,024 characters.                                                                      |
   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------+
   | type            | No              | String          | Type                                                                                                                            |
   |                 |                 |                 |                                                                                                                                 |
   |                 |                 |                 | -  variable                                                                                                                     |
   |                 |                 |                 |                                                                                                                                 |
   |                 |                 |                 | -  constants                                                                                                                    |
   |                 |                 |                 |                                                                                                                                 |
   |                 |                 |                 |    Default value: **variable**                                                                                                  |
   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table73508564230:

.. table:: **Table 7** Location data structure description

   +-----------+-----------+------+----------------------------------------------------------------+
   | Parameter | Mandatory | Type | Description                                                    |
   +===========+===========+======+================================================================+
   | x         | Yes       | Int  | Position of the node on the horizontal axis of the job canvas. |
   +-----------+-----------+------+----------------------------------------------------------------+
   | y         | Yes       | Int  | Position of the node on the vertical axis of the job canvas.   |
   +-----------+-----------+------+----------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table205031722162010:

.. table:: **Table 8** condition data structure description

   +-------------+-----------+--------+-----------------------------------------------------------------------------------------------+
   | Parameter   | Mandatory | Type   | Description                                                                                   |
   +=============+===========+========+===============================================================================================+
   | preNodeName | Yes       | String | Name of the previous node on which the current node depends.                                  |
   +-------------+-----------+--------+-----------------------------------------------------------------------------------------------+
   | expression  | Yes       | String | EL expression. If the calculation result of the EL expression is true, this node is executed. |
   +-------------+-----------+--------+-----------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table1273411423211:

.. table:: **Table 9** CronTrigger data structure description

   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter          | Mandatory       | Type                     | Description                                                                                                                                                                                                                                                                                                               |
   +====================+=================+==========================+===========================================================================================================================================================================================================================================================================================================================+
   | startTime          | Yes             | String                   | Scheduling start time in the format of yyyy-MM-dd'T'HH:mm:ssZ, which is an ISO 8601 time format. For example, 2018-10-22T23:59:59+08, which indicates that a job starts to be scheduled at 23:59:59 on October 22nd, 2018.                                                                                                |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | endTime            | No              | String                   | Scheduling end time in the format of yyyy-MM-dd'T'HH:mm:ssZ, which is an ISO 8601 time format. For example, 2018-10-22T23:59:59+08, which indicates that a job stops to be scheduled at 23:59:59 on October 22nd, 2018. If the end time is not set, the job will continuously be executed based on the scheduling period. |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | expression         | Yes             | String                   | Cron expression in the format of <second><minute><hour><day><month><week>. For details about the value input in each field, see :ref:`Table 12 <dataartsstudio_02_0087__en-us_topic_0181281297_table025633544816>`.                                                                                                       |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | expressionTimeZone | No              | String                   | Time zone corresponding to the Cron expression, for example, GMT+8. In the scheduling system, the expression time zone is converted to the server's system time zone. Conversion offset = Configured expression time zone (hour) - System time zone (hour)                                                                |
   |                    |                 |                          |                                                                                                                                                                                                                                                                                                                           |
   |                    |                 |                          | For example, if **expressionTimeZone** is GMT+2 and the server system time zone is GMT+8, the offset is -6. In terms of **expression = 0 0 8 \* \* ?**, the task will be actually executed at 02:00 based on the server's system time.                                                                                    |
   |                    |                 |                          |                                                                                                                                                                                                                                                                                                                           |
   |                    |                 |                          | Default value: time zone where DataArts Studio is located                                                                                                                                                                                                                                                                 |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | period             | Yes             | String                   | Job execution interval consisting of a time and time unit                                                                                                                                                                                                                                                                 |
   |                    |                 |                          |                                                                                                                                                                                                                                                                                                                           |
   |                    |                 |                          | Example: **1 hour**, **1 day**, **1 week**, **1 month**                                                                                                                                                                                                                                                                   |
   |                    |                 |                          |                                                                                                                                                                                                                                                                                                                           |
   |                    |                 |                          | The value must match the value of **expression**.                                                                                                                                                                                                                                                                         |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | dependPrePeriod    | No              | Boolean                  | Indicates whether to depend on the execution result of the current job's dependent job in the previous scheduling period.                                                                                                                                                                                                 |
   |                    |                 |                          |                                                                                                                                                                                                                                                                                                                           |
   |                    |                 |                          | Default value: false                                                                                                                                                                                                                                                                                                      |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | dependJob          | No              | DependJob data structure | Dependent job configuration. For details, see :ref:`Table 12 DependJob data structure description <dataartsstudio_02_0087__en-us_topic_0181281297_table10750194763920>`.                                                                                                                                                  |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | concurrent         | No              | Integer                  | Number of concurrent executions allowed                                                                                                                                                                                                                                                                                   |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__table13296440165119:

.. table:: **Table 10** Cron data structure description

   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter          | Mandatory       | Type                     | Description                                                                                                                                                                                                                                                                                                               |
   +====================+=================+==========================+===========================================================================================================================================================================================================================================================================================================================+
   | startTime          | Yes             | String                   | Scheduling start time in the format of yyyy-MM-dd'T'HH:mm:ssZ, which is an ISO 8601 time format. For example, 2018-10-22T23:59:59+08, which indicates that a job starts to be scheduled at 23:59:59 on October 22nd, 2018.                                                                                                |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | endTime            | No              | String                   | Scheduling end time in the format of yyyy-MM-dd'T'HH:mm:ssZ, which is an ISO 8601 time format. For example, 2018-10-22T23:59:59+08, which indicates that a job stops to be scheduled at 23:59:59 on October 22nd, 2018. If the end time is not set, the job will continuously be executed based on the scheduling period. |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | expression         | Yes             | String                   | Cron expression in the format of <second><minute><hour><day><month><week>. For details about the value input in each field, see :ref:`Table 12 <dataartsstudio_02_0087__en-us_topic_0181281297_table025633544816>`.                                                                                                       |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | expressionTimeZone | No              | String                   | Time zone corresponding to the Cron expression, for example, GMT+8. In the scheduling system, the expression time zone is converted to the server's system time zone. Conversion offset = Configured expression time zone (hour) - System time zone (hour)                                                                |
   |                    |                 |                          |                                                                                                                                                                                                                                                                                                                           |
   |                    |                 |                          | For example, if **expressionTimeZone** is GMT+2 and the server system time zone is GMT+8, the offset is -6. In terms of **expression = 0 0 8 \* \* ?**, the task will be actually executed at 02:00 based on the server's system time.                                                                                    |
   |                    |                 |                          |                                                                                                                                                                                                                                                                                                                           |
   |                    |                 |                          | Default value: time zone where DataArts Studio is located                                                                                                                                                                                                                                                                 |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | dependPrePeriod    | No              | Boolean                  | Indicates whether to depend on the execution result of the current job's dependent job in the previous scheduling period.                                                                                                                                                                                                 |
   |                    |                 |                          |                                                                                                                                                                                                                                                                                                                           |
   |                    |                 |                          | Default value: false                                                                                                                                                                                                                                                                                                      |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | dependJobs         | No              | DependJob data structure | Dependent job configuration. For details, see :ref:`Table 12 DependJob data structure description <dataartsstudio_02_0087__en-us_topic_0181281297_table10750194763920>`.                                                                                                                                                  |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | intervalType       | No              | String                   | Scheduling interval type. The following options are available:                                                                                                                                                                                                                                                            |
   |                    |                 |                          |                                                                                                                                                                                                                                                                                                                           |
   |                    |                 |                          | -  **minutes**                                                                                                                                                                                                                                                                                                            |
   |                    |                 |                          | -  **hours**                                                                                                                                                                                                                                                                                                              |
   |                    |                 |                          | -  **days**                                                                                                                                                                                                                                                                                                               |
   |                    |                 |                          | -  **weeks**                                                                                                                                                                                                                                                                                                              |
   |                    |                 |                          | -  **months**                                                                                                                                                                                                                                                                                                             |
   |                    |                 |                          | -  **seasons**                                                                                                                                                                                                                                                                                                            |
   |                    |                 |                          | -  **years**                                                                                                                                                                                                                                                                                                              |
   +--------------------+-----------------+--------------------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table94593714373:

.. table:: **Table 11** Event data structure description

   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                                                                                                                                               |
   +=================+=================+=================+===========================================================================================================================================================================================================================================================+
   | eventType       | Yes             | String          | Select the corresponding connection name and topic. When a new Kafka message is received, the job is triggered.                                                                                                                                           |
   |                 |                 |                 |                                                                                                                                                                                                                                                           |
   |                 |                 |                 | Set this parameter to **KAFKA**.                                                                                                                                                                                                                          |
   |                 |                 |                 |                                                                                                                                                                                                                                                           |
   |                 |                 |                 | Event type. Currently, only newly reported data events from the DIS stream can be monitored. Each time a data record is reported, the job runs once.                                                                                                      |
   |                 |                 |                 |                                                                                                                                                                                                                                                           |
   |                 |                 |                 | This parameter is set to **DIS**.                                                                                                                                                                                                                         |
   |                 |                 |                 |                                                                                                                                                                                                                                                           |
   |                 |                 |                 | Select the OBS path to be listened to. If new files exist in the path, scheduling is triggered. The path name can be referenced using variable Job.trigger.obsNewFiles. The prerequisite is that DIS notifications have been configured for the OBS path. |
   |                 |                 |                 |                                                                                                                                                                                                                                                           |
   |                 |                 |                 | Set this parameter to **OBS**.                                                                                                                                                                                                                            |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | failPolicy      | No              | String          | Job failure policy.                                                                                                                                                                                                                                       |
   |                 |                 |                 |                                                                                                                                                                                                                                                           |
   |                 |                 |                 | -  **SUSPEND**: Suspend the event.                                                                                                                                                                                                                        |
   |                 |                 |                 | -  **IGNORE**: Ignore the failure and process with the next event.                                                                                                                                                                                        |
   |                 |                 |                 |                                                                                                                                                                                                                                                           |
   |                 |                 |                 | Default value: **SUSPEND**                                                                                                                                                                                                                                |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | concurrent      | No              | int             | Number of the concurrently scheduled jobs.                                                                                                                                                                                                                |
   |                 |                 |                 |                                                                                                                                                                                                                                                           |
   |                 |                 |                 | Value range: 1 to 128                                                                                                                                                                                                                                     |
   |                 |                 |                 |                                                                                                                                                                                                                                                           |
   |                 |                 |                 | Default value: **1**                                                                                                                                                                                                                                      |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | readPolicy      | No              | String          | Access policy.                                                                                                                                                                                                                                            |
   |                 |                 |                 |                                                                                                                                                                                                                                                           |
   |                 |                 |                 | -  **LAST**: Access data from the last location.                                                                                                                                                                                                          |
   |                 |                 |                 | -  **NEW**: Access data from a new location.                                                                                                                                                                                                              |
   |                 |                 |                 |                                                                                                                                                                                                                                                           |
   |                 |                 |                 | Default value: **LAST**                                                                                                                                                                                                                                   |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table025633544816:

.. table:: **Table 12** Values in the Cron expression fields

   +--------+-------------+---------------------------+-------------------------------------------------+
   | Field  | Value Range | Allowed Special Character | Description                                     |
   +========+=============+===========================+=================================================+
   | Second | 0-59        | , - \* /                  | In the current version, only **0** is allowed.  |
   +--------+-------------+---------------------------+-------------------------------------------------+
   | Minute | 0-59        | , - \* /                  | None                                            |
   +--------+-------------+---------------------------+-------------------------------------------------+
   | Hour   | 0-23        | , - \* /                  | None                                            |
   +--------+-------------+---------------------------+-------------------------------------------------+
   | Day    | 1-31        | , - \* ? / L W C          | None                                            |
   +--------+-------------+---------------------------+-------------------------------------------------+
   | Month  | 1-12        | , - \* /                  | In the current version, only **\*** is allowed. |
   +--------+-------------+---------------------------+-------------------------------------------------+
   | Week   | 1-7         | , - \* ? / L C #          | Starting from Sunday.                           |
   +--------+-------------+---------------------------+-------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table10750194763920:

.. table:: **Table 13** DependJob data structure description

   +--------------------+-----------------+-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------+
   | Parameter          | Mandatory       | Type                              | Description                                                                                                                    |
   +====================+=================+===================================+================================================================================================================================+
   | jobs               | Yes             | List<String>                      | A list of dependent jobs. Only the existing jobs can be depended on.                                                           |
   +--------------------+-----------------+-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------+
   | dependPeriod       | No              | String                            | Dependency period.                                                                                                             |
   |                    |                 |                                   |                                                                                                                                |
   |                    |                 |                                   | -  **SAME_PERIOD**: To run a job or not depends on the execution result of its depended job in the current scheduling period.  |
   |                    |                 |                                   | -  **PRE_PERIOD**: To run a job or not depends on the execution result of its depended job in the previous scheduling period.  |
   |                    |                 |                                   |                                                                                                                                |
   |                    |                 |                                   | Default value: SAME_PERIOD                                                                                                     |
   +--------------------+-----------------+-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------+
   | dependFailPolicy   | No              | String                            | Dependency job failure policy.                                                                                                 |
   |                    |                 |                                   |                                                                                                                                |
   |                    |                 |                                   | -  **FAIL**: Stop the job and set the job to the failed state.                                                                 |
   |                    |                 |                                   | -  **IGNORE**: Continue to run the job.                                                                                        |
   |                    |                 |                                   | -  **SUSPEND**: Suspend the job.                                                                                               |
   |                    |                 |                                   |                                                                                                                                |
   |                    |                 |                                   | Default value: **FAIL**                                                                                                        |
   +--------------------+-----------------+-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------+
   | sameWorkSpaceJobs  | No              | DependWorkspaceJob data structure | List of dependent jobs in the current workspace. For details, see :ref:`Table 31 <dataartsstudio_02_0087__table672662142419>`. |
   +--------------------+-----------------+-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------+
   | otherWorkSpaceJobs | No              | DependWorkspaceJob data structure | List of dependent jobs in other workspaces. For details, see :ref:`Table 31 <dataartsstudio_02_0087__table672662142419>`.      |
   +--------------------+-----------------+-----------------------------------+--------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__table061012912:

.. table:: **Table 14** Property parameters

   ========= ========= ====== ==============
   Parameter Mandatory Type   Description
   ========= ========= ====== ==============
   name      Yes       String Property name
   value     Yes       String Property value
   ========= ========= ====== ==============

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table14737514253:

.. table:: **Table 15** Parameters of the Hive SQL node

   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                                   |
   +=================+=================+=================+===============================================================================================================================================+
   | scriptName      | Yes             | String          | Script name                                                                                                                                   |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | database        | No              | String          | Database name                                                                                                                                 |
   |                 |                 |                 |                                                                                                                                               |
   |                 |                 |                 | Database in the MRS Hive. The default value is **default**.                                                                                   |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | connectionName  | No              | String          | Name of a connection                                                                                                                          |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | scriptArgs      | No              | String          | Script parameter in format of key and value. Multiple parameters are separated by newlines (\\n), for example, **key1=value1\\nkey2=value2**. |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table995945865013:

.. table:: **Table 16** Parameters of the Spark SQL node

   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                                   |
   +=================+=================+=================+===============================================================================================================================================+
   | scriptName      | Yes             | String          | Script name                                                                                                                                   |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | database        | No              | String          | Database name                                                                                                                                 |
   |                 |                 |                 |                                                                                                                                               |
   |                 |                 |                 | Database in the MRS Spark SQL. The default value is **default**.                                                                              |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | connectionName  | No              | String          | Name of a connection                                                                                                                          |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | scriptArgs      | No              | String          | Script parameter in format of key and value. Multiple parameters are separated by newlines (\\n), for example, **key1=value1\\nkey2=value2**. |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table1844592865117:

.. table:: **Table 17** Parameters of the DWS SQL node

   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                                   |
   +=================+=================+=================+===============================================================================================================================================+
   | scriptName      | Yes             | String          | Script name                                                                                                                                   |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | database        | No              | String          | Database name                                                                                                                                 |
   |                 |                 |                 |                                                                                                                                               |
   |                 |                 |                 | Database in DWS. The default value is **postgres**.                                                                                           |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | connectionName  | No              | String          | Name of a connection                                                                                                                          |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | scriptArgs      | No              | String          | Script parameter in format of key and value. Multiple parameters are separated by newlines (\\n), for example, **key1=value1\\nkey2=value2**. |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table138307819914:

.. table:: **Table 18** Parameters of the DLI SQL node

   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                                   |
   +=================+=================+=================+===============================================================================================================================================+
   | scriptName      | Yes             | String          | Script name                                                                                                                                   |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | database        | No              | String          | Database name                                                                                                                                 |
   |                 |                 |                 |                                                                                                                                               |
   |                 |                 |                 | Database in DLI.                                                                                                                              |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | connectionName  | No              | String          | Name of a connection                                                                                                                          |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+
   | scriptArgs      | No              | String          | Script parameter in format of key and value. Multiple parameters are separated by newlines (\\n), for example, **key1=value1\\nkey2=value2**. |
   +-----------------+-----------------+-----------------+-----------------------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table16564191412525:

.. table:: **Table 19** Parameters of the shell node

   ============== ========= ====== =======================
   Parameter      Mandatory Type   Description
   ============== ========= ====== =======================
   scriptName     Yes       String Script name
   connectionName Yes       String Name of a connection
   arguments      No        String Shell script parameter.
   ============== ========= ====== =======================

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table10670192261712:

.. table:: **Table 20** Parameters of the CDM Job node

   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                                                                                             |
   +=================+=================+=================+=========================================================================================================================================================================================================+
   | clusterName     | Yes             | String          | Cluster name                                                                                                                                                                                            |
   |                 |                 |                 |                                                                                                                                                                                                         |
   |                 |                 |                 | You can obtain the cluster name from the CDM cluster list on the **DataArts Migration** page of the DataArts Studio console.                                                                            |
   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | jobName         | Yes             | String          | Job name                                                                                                                                                                                                |
   |                 |                 |                 |                                                                                                                                                                                                         |
   |                 |                 |                 | To obtain the job name, access the DataArts Studio console, choose **DataArts Migration**, click a cluster name on the **Cluster Management** page, and click **Job Management** on the displayed page. |
   +-----------------+-----------------+-----------------+---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table7791124293:

.. table:: **Table 21** Parameters of the CloudTableManager node

   +-----------------+-----------------+-----------------+--------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                          |
   +=================+=================+=================+======================================+
   | namespace       | No              | String          | namespaces                           |
   |                 |                 |                 |                                      |
   |                 |                 |                 | Default value: default               |
   +-----------------+-----------------+-----------------+--------------------------------------+
   | action          | Yes             | String          | Action type                          |
   |                 |                 |                 |                                      |
   |                 |                 |                 | -  **CREATE_TABLE**: Create a table. |
   |                 |                 |                 | -  **DELETE_TABLE**: Delete a table. |
   +-----------------+-----------------+-----------------+--------------------------------------+
   | table           | No              | String          | Table name                           |
   +-----------------+-----------------+-----------------+--------------------------------------+
   | columnFamily    | No              | String          | Column family                        |
   +-----------------+-----------------+-----------------+--------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table1782016134516:

.. table:: **Table 22** Parameters of the OBSManager node

   +-----------------+-----------------+-----------------+-----------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                             |
   +=================+=================+=================+=========================================+
   | action          | Yes             | String          | Action type                             |
   |                 |                 |                 |                                         |
   |                 |                 |                 | -  **CREATE_PATH**: Create an OBS path. |
   |                 |                 |                 | -  **DELETE_PATH**: Delete an OBS path. |
   +-----------------+-----------------+-----------------+-----------------------------------------+
   | path            | Yes             | String          | OBS path                                |
   +-----------------+-----------------+-----------------+-----------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table151457044312:

.. table:: **Table 23** Parameters of the RESTAPI node

   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                             |
   +=================+=================+=================+=========================================================================================================================+
   | url             | Yes             | String          | URL address                                                                                                             |
   |                 |                 |                 |                                                                                                                         |
   |                 |                 |                 | URL of the cloud service.                                                                                               |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------+
   | method          | Yes             | String          | HTTP method                                                                                                             |
   |                 |                 |                 |                                                                                                                         |
   |                 |                 |                 | -  GET                                                                                                                  |
   |                 |                 |                 | -  POST                                                                                                                 |
   |                 |                 |                 | -  PUT                                                                                                                  |
   |                 |                 |                 | -  DELETE                                                                                                               |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------+
   | headers         | No              | String          | HTTP message header in the format of <message header name>=<value>. Multiple message headers are separated by newlines. |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------+
   | body            | No              | String          | Message body                                                                                                            |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table7529228184419:

.. table:: **Table 24** Parameters of the SMN node

   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                      |
   +=================+=================+=================+==================================================================================================================+
   | topic           | Yes             | String          | SMN topic URN.                                                                                                   |
   |                 |                 |                 |                                                                                                                  |
   |                 |                 |                 | Perform the following operations to obtain an SMN topic URN:                                                     |
   |                 |                 |                 |                                                                                                                  |
   |                 |                 |                 | #. Log in to the management console.                                                                             |
   |                 |                 |                 | #. Click **Simple Message Notification** and choose **Topic Management** > **Topics** from the list on the left. |
   |                 |                 |                 |                                                                                                                  |
   |                 |                 |                 | You can obtain the SMN topic URN in the topic list.                                                              |
   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------------------------------------+
   | subject         | Yes             | String          | Message title, which is used as the subject of an email sent to a subscriber.                                    |
   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------------------------------------+
   | messageType     | Yes             | String          | Message type                                                                                                     |
   |                 |                 |                 |                                                                                                                  |
   |                 |                 |                 | -  NORMAL                                                                                                        |
   |                 |                 |                 | -  STRUCTURE                                                                                                     |
   |                 |                 |                 | -  TEMPLATE                                                                                                      |
   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------------------------------------+
   | message         | Yes             | String          | Message to be sent.                                                                                              |
   +-----------------+-----------------+-----------------+------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table10382111314287:

.. table:: **Table 25** Parameters of the MRS Spark node

   +------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | Parameter        | Mandatory       | Type            | Description                                                                                                 |
   +==================+=================+=================+=============================================================================================================+
   | clusterName      | Yes             | String          | MRS cluster name.                                                                                           |
   |                  |                 |                 |                                                                                                             |
   |                  |                 |                 | Perform the following operations to obtain the MRS cluster name:                                            |
   |                  |                 |                 |                                                                                                             |
   |                  |                 |                 | #. Log in to the management console.                                                                        |
   |                  |                 |                 | #. Click **MapReduce Service** and choose **Clusters** > **Active Clusters** from the left navigation pane. |
   |                  |                 |                 |                                                                                                             |
   |                  |                 |                 | You can obtain the cluster name from the active clusters.                                                   |
   +------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | jobName          | Yes             | String          | MRS job name.                                                                                               |
   |                  |                 |                 |                                                                                                             |
   |                  |                 |                 | The job name is user-defined.                                                                               |
   +------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | resourcePath     | Yes             | String          | OBS resource path of the custom Spark JAR package                                                           |
   +------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | parameters       | Yes             | String          | Custom parameters of the Spark JAR package                                                                  |
   |                  |                 |                 |                                                                                                             |
   |                  |                 |                 | You can specify parameters for a custom JAR package.                                                        |
   +------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | input            | No              | String          | Input path                                                                                                  |
   |                  |                 |                 |                                                                                                             |
   |                  |                 |                 | Input data path of the MRS Spark job. The path can be an HDFS or OBS path.                                  |
   +------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | output           | No              | String          | Output path                                                                                                 |
   |                  |                 |                 |                                                                                                             |
   |                  |                 |                 | Output data path of the MRS Spark job. The path can be an HDFS or OBS path.                                 |
   +------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | programParameter | No              | String          | Program parameter                                                                                           |
   |                  |                 |                 |                                                                                                             |
   |                  |                 |                 | Multiple key-value pairs are allowed and separated by vertical bars (|).                                    |
   +------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table8665818509:

.. table:: **Table 26** Parameters of the MapReduce node

   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                 |
   +=================+=================+=================+=============================================================================================================+
   | clusterName     | Yes             | String          | MRS cluster name.                                                                                           |
   |                 |                 |                 |                                                                                                             |
   |                 |                 |                 | Perform the following operations to obtain the MRS cluster name:                                            |
   |                 |                 |                 |                                                                                                             |
   |                 |                 |                 | #. Log in to the management console.                                                                        |
   |                 |                 |                 | #. Click **MapReduce Service** and choose **Clusters** > **Active Clusters** from the left navigation pane. |
   |                 |                 |                 |                                                                                                             |
   |                 |                 |                 | You can obtain the cluster name from the active clusters.                                                   |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | jobName         | Yes             | String          | MRS job name.                                                                                               |
   |                 |                 |                 |                                                                                                             |
   |                 |                 |                 | The job name is user-defined.                                                                               |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | resourcePath    | Yes             | String          | Resource path                                                                                               |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | parameters      | Yes             | String          | Job parameters                                                                                              |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | input           | Yes             | String          | Input path                                                                                                  |
   |                 |                 |                 |                                                                                                             |
   |                 |                 |                 | Input data path of the MapReduce job. The path can be an HDFS or OBS path.                                  |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | output          | Yes             | String          | Output path                                                                                                 |
   |                 |                 |                 |                                                                                                             |
   |                 |                 |                 | Output data path of the MapReduce job. The path can be an HDFS or OBS path.                                 |
   +-----------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table05441421115:

.. table:: **Table 27** Parameters of the DLI Spark node

   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                  |
   +=================+=================+=================+==============================================================================================+
   | clusterName     | Yes             | String          | DLI queue name                                                                               |
   |                 |                 |                 |                                                                                              |
   |                 |                 |                 | Perform the following operations to obtain the DLI queue name:                               |
   |                 |                 |                 |                                                                                              |
   |                 |                 |                 | #. Log in to the management console.                                                         |
   |                 |                 |                 | #. Click **Data Lake Insight** and then **Queue Management**.                                |
   |                 |                 |                 |                                                                                              |
   |                 |                 |                 | You can obtain the queue name from the queue management list.                                |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------+
   | jobName         | Yes             | String          | DLI job name.                                                                                |
   |                 |                 |                 |                                                                                              |
   |                 |                 |                 | Perform the following operations to obtain the job name:                                     |
   |                 |                 |                 |                                                                                              |
   |                 |                 |                 | #. Log in to the management console.                                                         |
   |                 |                 |                 | #. Click **Data Lake Insight** and then **Spark Jobs**.                                      |
   |                 |                 |                 | #. Choose **Job Management**.                                                                |
   |                 |                 |                 |                                                                                              |
   |                 |                 |                 | You can obtain the job name from the job management list.                                    |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------+
   | resourceType    | No              | String          | Type of the running resource of the DLI job . This parameter is optional.                    |
   |                 |                 |                 |                                                                                              |
   |                 |                 |                 | 1. OBS path: OBS                                                                             |
   |                 |                 |                 |                                                                                              |
   |                 |                 |                 | 2. DLI package: DLIResources                                                                 |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------+
   | jobClass        | No              | String          | Main class name. When the application type is **.jar**, the main class name cannot be empty. |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------+
   | resourcePath    | Yes             | String          | JAR package resource path.                                                                   |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------+
   | jarArgs         | No              | String          | Main-class entry parameter.                                                                  |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------+
   | sparkConfig     | No              | String          | Running parameter of the Spark job.                                                          |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__en-us_topic_0181281297_table16144647194817:

.. table:: **Table 28** BasicConfig job information

   +-----------------+-----------+--------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory | Type               | Description                                                                                                                                                                                                                                                                             |
   +=================+===========+====================+=========================================================================================================================================================================================================================================================================================+
   | owner           | No        | String             | Job owner. The length cannot exceed 128 characters.                                                                                                                                                                                                                                     |
   +-----------------+-----------+--------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | isIgnoreWaiting | No        | integer            | Whether to exclude waiting time from the instance timeout duration. The value can be **0** or **1**. **0** indicates that the waiting time is not excluded from the instance timeout duration, and **1** indicates that the waiting time is excluded from the instance timeout duration |
   +-----------------+-----------+--------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | taskPriority    | No        | int                | Job priority. The value ranges from 0 to 2. The default value is **0**. **0** indicates a top priority, **1** indicates a medium priority, and **2** indicates a low priority.                                                                                                          |
   +-----------------+-----------+--------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | executeUser     | No        | String             | Job execution user. The value must be an existing username.                                                                                                                                                                                                                             |
   +-----------------+-----------+--------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | instanceTimeout | No        | int                | Instance timeout interval. The unit is minute. The value ranges from 5 to 1440. The default value is **60**.                                                                                                                                                                            |
   +-----------------+-----------+--------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | customFields    | No        | Map<String,String> | User-defined field. The length cannot exceed 2048 characters.                                                                                                                                                                                                                           |
   +-----------------+-----------+--------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | agency          | No        | String             | Agency name                                                                                                                                                                                                                                                                             |
   +-----------------+-----------+--------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | tags            | No        | List<String>       | Job tags                                                                                                                                                                                                                                                                                |
   +-----------------+-----------+--------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__table5651646154916:

.. table:: **Table 29** Parameters of the MRS Flink node

   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | Parameter           | Mandatory       | Type            | Description                                                                                                 |
   +=====================+=================+=================+=============================================================================================================+
   | clusterName         | Yes             | String          | MRS cluster name.                                                                                           |
   |                     |                 |                 |                                                                                                             |
   |                     |                 |                 | Perform the following operations to obtain the MRS cluster name:                                            |
   |                     |                 |                 |                                                                                                             |
   |                     |                 |                 | #. Log in to the management console.                                                                        |
   |                     |                 |                 | #. Click **MapReduce Service** and choose **Clusters** > **Active Clusters** from the left navigation pane. |
   |                     |                 |                 |                                                                                                             |
   |                     |                 |                 | You can obtain the cluster name from the active clusters.                                                   |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | jobName             | Yes             | String          | MRS job name.                                                                                               |
   |                     |                 |                 |                                                                                                             |
   |                     |                 |                 | The job name is user-defined.                                                                               |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | flinkJobType        | Yes             | String          | Flink job type, which can be **Flink SQL** or **Flink JAR**                                                 |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | flinkJobProcessType | Yes             | String          | Flink job processing mode, which can be batch or stream                                                     |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | scriptName          | No              | String          | SQL script associated with the Flink SQL job                                                                |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | resourcePath        | No              | String          | OBS resource path of the custom Flink JAR package                                                           |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | input               | No              | String          | Input path                                                                                                  |
   |                     |                 |                 |                                                                                                             |
   |                     |                 |                 | Input data path of the MRS Flink job. The path can be an HDFS or OBS path.                                  |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | output              | No              | String          | Output path                                                                                                 |
   |                     |                 |                 |                                                                                                             |
   |                     |                 |                 | Output data path of the MRS Flink job. The path can be an HDFS or OBS path.                                 |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | programParameter    | No              | String          | Program parameter                                                                                           |
   |                     |                 |                 |                                                                                                             |
   |                     |                 |                 | Multiple key-value pairs are allowed and separated by vertical bars (|).                                    |
   +---------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__table17290145314509:

.. table:: **Table 30** Parameters of the MRS HetuEngine node

   +-------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | Parameter         | Mandatory       | Type            | Description                                                                                                 |
   +===================+=================+=================+=============================================================================================================+
   | clusterName       | Yes             | String          | MRS cluster name.                                                                                           |
   |                   |                 |                 |                                                                                                             |
   |                   |                 |                 | Perform the following operations to obtain the MRS cluster name:                                            |
   |                   |                 |                 |                                                                                                             |
   |                   |                 |                 | #. Log in to the management console.                                                                        |
   |                   |                 |                 | #. Click **MapReduce Service** and choose **Clusters** > **Active Clusters** from the left navigation pane. |
   |                   |                 |                 |                                                                                                             |
   |                   |                 |                 | You can obtain the cluster name from the active clusters.                                                   |
   +-------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | jobName           | Yes             | String          | MRS job name.                                                                                               |
   |                   |                 |                 |                                                                                                             |
   |                   |                 |                 | The job name is user-defined.                                                                               |
   +-------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | statementOrScript | Yes             | String          | Whether to use an SQL statement for the node or associate an SQL script with the node                       |
   +-------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | scriptName        | No              | String          | SQL script to be associated with the node                                                                   |
   +-------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | statement         | No              | String          | Custom content of the SQL statement                                                                         |
   +-------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | Data Warehouse    | Yes             | String          | Data connection required by HetuEngine                                                                      |
   +-------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | Schema            | Yes             | String          | Name of the schema to be accessed through HetuEngine                                                        |
   +-------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | Database          | Yes             | String          | Name of the database to be accessed through HetuEngine                                                      |
   +-------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+
   | Queue             | No              | String          | Name of the resource queue required by HetuEngine                                                           |
   +-------------------+-----------------+-----------------+-------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0087__table672662142419:

.. table:: **Table 31** DependWorkSpaceJob data structure description

   +--------------------------+-----------+---------+-------------------------------------------------------------+
   | Parameter                | Mandatory | Type    | Description                                                 |
   +==========================+===========+=========+=============================================================+
   | workSpace                | Yes       | String  | Workspace name                                              |
   +--------------------------+-----------+---------+-------------------------------------------------------------+
   | workSpaceId              | No        | String  | Workspace ID                                                |
   +--------------------------+-----------+---------+-------------------------------------------------------------+
   | jobName                  | Yes       | String  | Job name                                                    |
   +--------------------------+-----------+---------+-------------------------------------------------------------+
   | dependOnLastPeriod       | No        | Boolean | Whether to depend on the latest instance of an upstream job |
   +--------------------------+-----------+---------+-------------------------------------------------------------+
   | dependType               | No        | String  | Dependency rule                                             |
   +--------------------------+-----------+---------+-------------------------------------------------------------+
   | dependOnLastNPeriodValue | No        | Integer | Number of previous periods on which the job depends         |
   +--------------------------+-----------+---------+-------------------------------------------------------------+

Example Request
---------------

View details about job **myJob**.

.. code-block:: text

   GET /v1/b384b9e9ab9b4ee8994c8633aabc9505/jobs/myJob

Example Response
----------------

.. note::

   If **dependencies=true** is contained in the parameters for calling the API used to query job details, the downstream jobs (first layer) that depend on the current job are returned.

   .. code-block:: text

      GET /v1/b384b9e9ab9b4ee8994c8633aabc9505/jobs/xxx_1?dependencies=true
      xxx_1 indicates the job name.
      The response message returns the downstream jobs that depend on the current job, as shown in the downstreamJobs field in the following example response message:

-  Success response

   .. code-block::

      {
          "basicConfig": {
              "agency": "",
              "customFields": {},
              "executeUser": "",
              "instanceTimeout": 0,
              "owner": "test_user",
              "priority": 0,
              "tags": {}
          },
          "cleanoverdueDays": "60",
          "cleanWaitingJob": "cleanup",
          "createTime": "1695642745000",
          "downstreamJobs": [
              {
                "jobId": "163240",
                "jobName": "xxx_2",
                "workSpace": "workspace_name"
              }
          ],
          "description": "",
          "emptyRunningJob": "0",
          "id": 608627,
          "lastUpdateUser": "test_user",
          "logPath": "obs://dlf-test-log",
          "name": "myJob",



          "nodes": [
              {
                  "failPolicy": "FAIL_CHILD",
                  "location": {
                      "x": "-45.5",
                      "y": "-134.5"
                  },
                  "maxExecutionTime": 360,
                  "name": "MRS_Hive_SQL",
                  "pollingInterval": 20,
                  "preNodeName": [],
                  "properties": [
                      {
                          "name": "scriptName",
                          "value": "test_hive_sql"
                      },
                      {
                          "name": "connectionName",
                          "value": "mrs_hive_test"
                      },
                      {
                          "name": "database",
                          "value": "default"
                      },
                      {
                          "name": "scriptArgs",
                          "value": "test_var=111"
                      }
                  ],
                  "retryInterval": 120,
                  "retryTimes": 0,
                  "type": "HiveSQL"
              }
          ],
          "processType": "BATCH",
          "schedule": {
              "type": "CRON"
          }
      }

-  Failure response

   HTTP status code 400

   .. code-block::

      {
          "error_code":"DLF.30100",
          "error_msg":"The job does not exists."
      }
