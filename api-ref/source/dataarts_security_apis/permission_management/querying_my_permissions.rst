:original_name: ListSecurityMemberPermissions.html

.. _ListSecurityMemberPermissions:

Querying My Permissions
=======================

Function
--------

This API is used to query my permissions and permissions of workspace accounts.

Calling Method
--------------

For details, see :ref:`Calling APIs <making_request>`.

URI
---

GET /v1/{project_id}/security/permission-governance/my-permissions

.. table:: **Table 1** Path Parameters

   +------------+-----------+--------+-------------------------------------------------------------------------------------------------------------------------+
   | Parameter  | Mandatory | Type   | Description                                                                                                             |
   +============+===========+========+=========================================================================================================================+
   | project_id | Yes       | String | Project ID. For details about how to obtain the project ID, see :ref:`Project ID and Account ID <projectid_accountid>`. |
   +------------+-----------+--------+-------------------------------------------------------------------------------------------------------------------------+

.. table:: **Table 2** Query Parameters

   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                    |
   +=================+=================+=================+================================================================================================================+
   | user_name       | No              | String          | User Name                                                                                                      |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------+
   | limit           | No              | Integer         | Number of items displayed on each page                                                                         |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------+
   | offset          | No              | Integer         | Offset, which is the position where the query starts. The value must be greater than or equal to 0.            |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------+
   | datasource_type | No              | String          | Data source type. The value is HIVE.                                                                           |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------+
   | database_name   | No              | String          | Database                                                                                                       |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------+
   | table_name      | No              | String          | Table Name                                                                                                     |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------+
   | account_type    | No              | String          | Permission Account Type                                                                                        |
   |                 |                 |                 |                                                                                                                |
   |                 |                 |                 | -  SELF_ACCOUNT: personal account permission                                                                   |
   |                 |                 |                 |                                                                                                                |
   |                 |                 |                 | -  WORKSPACE_ACCOUNT: space scheduling account permission                                                      |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------+
   | expire_status   | No              | String          | Permission status. For details, see REVOKE_FAILED,TO_BE_REVOKE,INACTIVE,PERMANENTLY_ACTIVE,ACTIVE,EXPIRE_SOON. |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------+
   | order_by        | No              | String          | Sorting parameter, EXPIRE_TIME                                                                                 |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------+
   | order_by_asc    | No              | Boolean         | Sorting order. **true** indicates the ascending order, and **false** indicates the descending order.           |
   +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------------------------+

Request Parameters
------------------

.. table:: **Table 3** Request header parameters

   +--------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter    | Mandatory | Type   | Description                                                                                                                                                                             |
   +==============+===========+========+=========================================================================================================================================================================================+
   | workspace    | Yes       | String | Workspace ID. For details about how to obtain the workspace ID, see :ref:`Instance ID and Workspace ID <dataartsstudio_02_0350>`.                                                       |
   +--------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | X-Auth-Token | Yes       | String | IAM token, which is obtained by calling the IAM API for obtaining a user token (value of X-Subject-Token in the response header). This parameter is mandatory for token authentication. |
   +--------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 4** Response body parameters

   +-----------+-------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------+
   | Parameter | Type                                                                                                  | Description                                                               |
   +===========+=======================================================================================================+===========================================================================+
   | total     | Long                                                                                                  | Total number of permissions                                               |
   +-----------+-------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------+
   | result    | Array of :ref:`AccountPermission <listsecuritymemberpermissions__response_accountpermission>` objects | Member permission list (including permission set and permission approval) |
   +-----------+-------------------------------------------------------------------------------------------------------+---------------------------------------------------------------------------+

.. _listsecuritymemberpermissions__response_accountpermission:

.. table:: **Table 5** AccountPermission

   +-------------------------+-----------------------+------------------------------------------+
   | Parameter               | Type                  | Description                              |
   +=========================+=======================+==========================================+
   | cluster_id              | String                | Cluster ID                               |
   +-------------------------+-----------------------+------------------------------------------+
   | cluster_name            | String                | Cluster name                             |
   +-------------------------+-----------------------+------------------------------------------+
   | column_name             | String                | Parameter                                |
   +-------------------------+-----------------------+------------------------------------------+
   | database_name           | String                | Database Name                            |
   +-------------------------+-----------------------+------------------------------------------+
   | datasource_type         | String                | Data source type. The value is HIVE.     |
   +-------------------------+-----------------------+------------------------------------------+
   | expire_msg              | String                | Expiration information                   |
   +-------------------------+-----------------------+------------------------------------------+
   | expire_status           | String                | Permission Status                        |
   |                         |                       |                                          |
   |                         |                       | -  REVOKE_FAILED: Recycling failed.      |
   |                         |                       |                                          |
   |                         |                       | -  TO_BE_REVOKE (to be reclaimed)        |
   |                         |                       |                                          |
   |                         |                       | -  INACTIVE has expired.                 |
   |                         |                       |                                          |
   |                         |                       | -  PERMANENTLY_ACTIVE: permanently valid |
   |                         |                       |                                          |
   |                         |                       | -  ACTIVE is taking effect.              |
   |                         |                       |                                          |
   |                         |                       | -  EXPIRE_SOON Is About to Expire        |
   +-------------------------+-----------------------+------------------------------------------+
   | expire_time             | Long                  | Expiration time                          |
   +-------------------------+-----------------------+------------------------------------------+
   | id                      | String                | Permission ID.                           |
   +-------------------------+-----------------------+------------------------------------------+
   | instance_id             | String                | Instance ID.                             |
   +-------------------------+-----------------------+------------------------------------------+
   | member_id               | String                | Member ID                                |
   +-------------------------+-----------------------+------------------------------------------+
   | member_name             | String                | Member name.                             |
   +-------------------------+-----------------------+------------------------------------------+
   | permission_action       | String                | Permission types                         |
   |                         |                       |                                          |
   |                         |                       | -  All permissions                       |
   |                         |                       |                                          |
   |                         |                       | -  SELECT query                          |
   |                         |                       |                                          |
   |                         |                       | -  UPDATE: modifies a table.             |
   |                         |                       |                                          |
   |                         |                       | -  CREATE CREATE TABLE                   |
   |                         |                       |                                          |
   |                         |                       | -  DROP: Delete a table.                 |
   |                         |                       |                                          |
   |                         |                       | -  ALTER: modifies the table structure.  |
   |                         |                       |                                          |
   |                         |                       | -  INDEX Is About to Expire              |
   |                         |                       |                                          |
   |                         |                       | -  LOCK                                  |
   |                         |                       |                                          |
   |                         |                       | -  READ                                  |
   |                         |                       |                                          |
   |                         |                       | -  WRITE Write                           |
   +-------------------------+-----------------------+------------------------------------------+
   | permission_action_code  | Long                  | Permission bitmap                        |
   +-------------------------+-----------------------+------------------------------------------+
   | project_id              | String                | The project ID.                          |
   +-------------------------+-----------------------+------------------------------------------+
   | row_level_security      | String                | Row-level permission expression          |
   +-------------------------+-----------------------+------------------------------------------+
   | row_level_security_desc | String                | Row-level permission description         |
   +-------------------------+-----------------------+------------------------------------------+
   | schema_name             | String                | Schema name                              |
   +-------------------------+-----------------------+------------------------------------------+
   | table_name              | String                | Table Name                               |
   +-------------------------+-----------------------+------------------------------------------+
   | workspace_id            | String                | Workspace ID.                            |
   +-------------------------+-----------------------+------------------------------------------+

**Status code: 400**

.. table:: **Table 6** Response body parameters

   ========== ====== ==============
   Parameter  Type   Description
   ========== ====== ==============
   error_code String Error code.
   error_msg  String Error message.
   ========== ====== ==============

Example Requests
----------------

.. code-block::

   /v1/0833a5737480d53b2f25c010dc1a7b88/security/permission-governance/my-permissions?datasource_type=HIVE&offset=0&limit=10

Example Responses
-----------------

**Status code: 200**

ok

.. code-block::

   {
     "result" : [ {
       "cluster_id" : "123456",
       "cluster_name" : "mrs_noauth_autotest_do_not_del",
       "column_name" : "*",
       "database_name" : "dls",
       "datasource_type" : "HIVE",
       "expire_msg" : "MRS ranger connection does not exist. Please go to the management center to create a MRS ranger connection for the cluster: [mrs_noauth_autotest_do_not_del].",
       "expire_status" : "REVOKE_FAILED",
       "expire_time" : 1762099200000,
       "id" : "00279a40593d411abd2fdfdc1a4d3480",
       "instance_id" : "dd97167b873d4a79b2aad54d4370a3bc",
       "member_id" : "0833a573fe80d5401f6dc010a775569a",
       "member_name" : "ei_member",
       "permission_action" : "SELECT",
       "permission_action_code" : 2,
       "project_id" : "0833a5737480d53b2f25c010dc1a7b88",
       "row_level_security" : null,
       "row_level_security_desc" : null,
       "schema_name" : "",
       "table_name" : "aa11111",
       "workspace_id" : "4f6186e2483245bf87a3b8a907ad5595"
     } ],
     "total" : 227
   }

Status Codes
------------

=========== ===========
Status Code Description
=========== ===========
200         ok
400         Bad Request
=========== ===========
