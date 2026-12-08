:original_name: BatchUpdateSecurityMemberPermissionExpireTime.html

.. _BatchUpdateSecurityMemberPermissionExpireTime:

Changing the Validity Periods of Permissions
============================================

Function
--------

This API is used to change the validity periods of permissions.

Calling Method
--------------

For details, see :ref:`Calling APIs <making_request>`.

URI
---

PUT /v1/{project_id}/security/permission-governance/batch-update-expire-time

.. table:: **Table 1** Path Parameters

   +------------+-----------+--------+-------------------------------------------------------------------------------------------------------------------------+
   | Parameter  | Mandatory | Type   | Description                                                                                                             |
   +============+===========+========+=========================================================================================================================+
   | project_id | Yes       | String | Project ID. For details about how to obtain the project ID, see :ref:`Project ID and Account ID <projectid_accountid>`. |
   +------------+-----------+--------+-------------------------------------------------------------------------------------------------------------------------+

Request Parameters
------------------

.. table:: **Table 2** Request header parameters

   +--------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter    | Mandatory | Type   | Description                                                                                                                                                                             |
   +==============+===========+========+=========================================================================================================================================================================================+
   | workspace    | Yes       | String | Workspace ID. For details about how to obtain the workspace ID, see :ref:`Instance ID and Workspace ID <dataartsstudio_02_0350>`.                                                       |
   +--------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | X-Auth-Token | Yes       | String | IAM token, which is obtained by calling the IAM API for obtaining a user token (value of X-Subject-Token in the response header). This parameter is mandatory for token authentication. |
   +--------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. table:: **Table 3** Request body parameters

   +-------------+-----------+------------------+-----------------------------------------------------------------------------------------------------------------+
   | Parameter   | Mandatory | Type             | Description                                                                                                     |
   +=============+===========+==================+=================================================================================================================+
   | ids         | No        | Array of strings | IDs of permissions. For how to obtain them, see :ref:`Querying My Permissions <listsecuritymemberpermissions>`. |
   +-------------+-----------+------------------+-----------------------------------------------------------------------------------------------------------------+
   | expire_time | No        | Long             | Expiration time                                                                                                 |
   +-------------+-----------+------------------+-----------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 4** Response body parameters

   +-----------+---------------------------------------------------------------------------------------------------+--------------------------------+
   | Parameter | Type                                                                                              | Description                    |
   +===========+===================================================================================================+================================+
   | results   | Array of :ref:`results <batchupdatesecuritymemberpermissionexpiretime__response_results>` objects | Validity period update result. |
   +-----------+---------------------------------------------------------------------------------------------------+--------------------------------+

.. _batchupdatesecuritymemberpermissionexpiretime__response_results:

.. table:: **Table 5** results

   ========= ====== ============================================
   Parameter Type   Description
   ========= ====== ============================================
   id        String Permission ID.
   message   String Validity period update result.
   status    Long   Update result status. 1: success; 0: failure
   ========= ====== ============================================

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

   {
     "ids" : [ "2de2408f26c548749c626d98198c72b5", "4b207b31601344839a9c95e04897b070" ],
     "expire_time" : 1746171604873
   }

Example Responses
-----------------

**Status code: 200**

ok

.. code-block::

   {
     "results" : [ {
       "id" : "d8663da89c9a43efae8b6a8fa7a3892e",
       "message" : null,
       "status" : 1
     } ]
   }

Status Codes
------------

=========== ===========
Status Code Description
=========== ===========
200         ok
400         Bad Request
=========== ===========
