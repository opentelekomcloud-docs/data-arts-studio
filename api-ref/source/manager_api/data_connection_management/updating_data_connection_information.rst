:original_name: UpdateDataconnection.html

.. _UpdateDataconnection:

Updating Data Connection Information
====================================

Function
--------

This API is used to update information about a data connection.

Calling Method
--------------

For details, see :ref:`Calling APIs <making_request>`.

URI
---

PUT /v1/{project_id}/data-connections/{data_connection_id}

.. table:: **Table 1** Path Parameters

   +--------------------+-----------+--------+------------------------------------------------------------------------------------------------------------+
   | Parameter          | Mandatory | Type   | Description                                                                                                |
   +====================+===========+========+============================================================================================================+
   | data_connection_id | Yes       | String | Data connection ID, which can be obtained from the :ref:`data connection list <listdataconnections>`.      |
   +--------------------+-----------+--------+------------------------------------------------------------------------------------------------------------+
   | project_id         | Yes       | String | Project ID. For details about how to obtain it, see :ref:`Project ID and Account ID <projectid_accountid>` |
   +--------------------+-----------+--------+------------------------------------------------------------------------------------------------------------+

Request Parameters
------------------

.. table:: **Table 2** Request header parameters

   +--------------+-----------+--------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter    | Mandatory | Type   | Description                                                                                                                                                                                                                                                        |
   +==============+===========+========+====================================================================================================================================================================================================================================================================+
   | X-Auth-Token | Yes       | String | User token. This parameter is mandatory when :ref:`token authentication <dataartsstudio_02_0010>` is used. You can obtain it from the value of **X-Subject-Token** in the response message header returned by the "Obtaining a User Token" API of the IAM service. |
   +--------------+-----------+--------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | workspace    | Yes       | String | Workspace ID. For details about how to obtain it, see :ref:`Instance ID and Workspace ID <dataartsstudio_02_0350>`.                                                                                                                                                |
   +--------------+-----------+--------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. table:: **Table 3** Request body parameters

   +-----------------+-----------+-------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory | Type                                                                                      | Description                                                                                      |
   +=================+===========+===========================================================================================+==================================================================================================+
   | mode            | No        | Integer                                                                                   | Workspace mode. The options are 0 (simple mode) and 1 (enterprise mode). The default value is 0. |
   +-----------------+-----------+-------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+
   | data_source_vos | No        | Array of :ref:`ApigDataSourceVo <updatedataconnection__request_apigdatasourcevo>` objects | Data source structure                                                                            |
   +-----------------+-----------+-------------------------------------------------------------------------------------------+--------------------------------------------------------------------------------------------------+

.. _updatedataconnection__request_apigdatasourcevo:

.. table:: **Table 4** ApigDataSourceVo

   +----------------+-----------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter      | Mandatory | Type    | Description                                                                                                                                                                                                |
   +================+===========+=========+============================================================================================================================================================================================================+
   | dw_name        | Yes       | String  | Data connection type, which is customized during connection creation and obtained from :ref:`Querying the Data Connection List <listdataconnections>` during connection editting.                          |
   +----------------+-----------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | dw_type        | Yes       | String  | Data connection type, for example, DWS, DLI, Hive, RDS, or SparkSQL. You can view all data connection types on the console and obtain data connections from :ref:`Data Connections <listdataconnections>`. |
   +----------------+-----------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | dw_config      | Yes       | Object  | Configuration items for the data connection. They vary depending on the connection type. You are advised to debug them on the console.                                                                     |
   +----------------+-----------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | dw_category    | No        | String  | Data connection label.                                                                                                                                                                                     |
   +----------------+-----------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | create_user    | No        | String  | Data connection creator                                                                                                                                                                                    |
   +----------------+-----------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | create_time    | No        | Number  | Data connection creation time, which is a timestamp                                                                                                                                                        |
   +----------------+-----------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | agent_id       | No        | String  | CDM cluster ID. For details about how to obtain it, see :ref:`Querying the Cluster List <listclusters>`.                                                                                                   |
   +----------------+-----------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | agent_name     | No        | String  | Agent cluster name. For details about how to obtain it, see :ref:`Querying the Cluster List <listclusters>`                                                                                                |
   +----------------+-----------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | dw_id          | No        | String  | Data connection ID, which can be obtained from ListDataconnections.xml.                                                                                                                                    |
   +----------------+-----------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | qualified_name | No        | String  | Qualified data connection name                                                                                                                                                                             |
   +----------------+-----------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | description    | No        | String  | Data connection description.                                                                                                                                                                               |
   +----------------+-----------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | env_type       | No        | Integer | Environment type. Value **0** indicates the development environment, and **1** indicates the production environment.                                                                                       |
   +----------------+-----------+---------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 200**

The data connection information is updated.

**Status code: 400**

.. table:: **Table 5** Response body parameters

   ========== ====== ===========================
   Parameter  Type   Description
   ========== ====== ===========================
   error_msg  String Returned error information.
   error_code String Returned error code.
   ========== ====== ===========================

**Status code: 500**

.. table:: **Table 6** Response body parameters

   ========== ====== ===========================
   Parameter  Type   Description
   ========== ====== ===========================
   error_msg  String Returned error information.
   error_code String Returned error code.
   ========== ====== ===========================

Example Requests
----------------

.. code-block::

   {
     "mode" : 0,
     "data_source_vos" : [ {
       "dw_config" : {
         "clusterId" : "353ff458-a560-413e-9b84-33f930cb8057",
         "clusterName" : "mrs_3x_autotest_do_not_del",
         "dbUserName" : "xxxxxx",
         "dbPassword" : "xxxxxx",
         "kmsId" : "a721616c-9a12-47b1-a805-3cfcd3e63cd7",
         "kmsName" : "KMS-1111",
         "mrsConnectionType" : "agent"
       },
       "dw_type" : "HBASE",
       "dw_name" : "test_hbase_01",
       "agent_id" : "91f81a12-75c5-43ce-aab8-7149ecef3b17",
       "agent_name" : "cdm-4autotest-nodelete",
       "create_user" : "",
       "create_time" : 1606879861750,
       "qualified_name" : "hive@192.168.0.4-dayu_cdc_w00591497.62099355b894428e8916573ae635f1f9-workspace-e96e2cddce4340acb61591f8f570059d",
       "env_type" : 0,
       "description" : "Sample Parameters",
       "dw_category" : "test"
     } ]
   }

Example Responses
-----------------

**Status code: 200**

The data connection information is updated.

.. code-block::

   {
     "is_success" : true,
     "message" : null
   }

**Status code: 400**

Bad request.

.. code-block::

   {
     "error_code" : "DAYU.4402",
     "error_msg" : "The operation failed, detail msg {0}."
   }

**Status code: 500**

Internal server error.

.. code-block::

   {
     "error_code" : "DAYU.3531",
     "error_msg" : "Internal server error: {0}"
   }

Status Codes
------------

=========== ===========================================
Status Code Description
=========== ===========================================
200         The data connection information is updated.
400         Bad request.
500         Internal server error.
=========== ===========================================
