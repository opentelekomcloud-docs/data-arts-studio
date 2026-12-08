:original_name: CreateSecurityDataCategory.html

.. _CreateSecurityDataCategory:

Creating a Data Classification
==============================

Function
--------

This API is used to create a data classification.

Calling Method
--------------

For details, see :ref:`Calling APIs <making_request>`.

URI
---

POST /v1/{project_id}/security/data-category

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

   +---------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter     | Mandatory | Type   | Description                                                                                                                                                                                   |
   +===============+===========+========+===============================================================================================================================================================================================+
   | category_name | Yes       | String | Data category name.                                                                                                                                                                           |
   +---------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | description   | No        | String | Data category description.                                                                                                                                                                    |
   +---------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | parent_id     | No        | String | Parent data category ID, which is obtained by calling the API for querying the data category list. The parent data category ID of the outermost data category is -1. The default value is -1. |
   +---------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 4** Response body parameters

   ============== ======= =====================================
   Parameter      Type    Description
   ============== ======= =====================================
   category_id    String  Data category ID.
   category_name  String  Data category name.
   description    String  Data category description.
   category_level Integer Data classification level.
   root_id        String  Root node of the classification tree.
   parent_id      String  Parent category node.
   category_path  String  Category tree path.
   create_by      String  Creator.
   create_time    Long    Creation time.
   update_by      String  Updater.
   update_time    Long    Update time.
   ============== ======= =====================================

**Status code: 400**

.. table:: **Table 5** Response body parameters

   ========== ====== ==============
   Parameter  Type   Description
   ========== ====== ==============
   error_code String Error code.
   error_msg  String Error message.
   ========== ====== ==============

Example Requests
----------------

.. code-block::

   /v1/0833a5737480d53b2f25c010dc1a7b88/security/data-category

   {
     "category_name" : "category_1",
     "description" : "description",
     "parent_id" : -1
   }

Example Responses
-----------------

**Status code: 200**

OK

.. code-block::

   {
     "category_id" : "test_id",
     "category_level" : 0,
     "category_name" : "category_1",
     "category_path" : "category_1",
     "create_by" : "test_user_name",
     "create_time" : 1716605035984,
     "description" : "",
     "parent_id" : -1,
     "root_id" : "test_id",
     "update_by" : null,
     "update_time" : null
   }

Status Codes
------------

=========== ===========
Status Code Description
=========== ===========
200         OK
400         Bad Request
=========== ===========
