:original_name: BatchStopQualityInstances.html

.. _BatchStopQualityInstances:

Stopping Instances
==================

Function
--------

This API is used to stop instances.

Calling Method
--------------

For details, see :ref:`Calling APIs <making_request>`.

URI
---

POST /v2/{project_id}/quality/instances/batch-stop

.. table:: **Table 1** Path Parameters

   +------------+-----------+--------+-------------------------------------------------------------------------------------------------------------+
   | Parameter  | Mandatory | Type   | Description                                                                                                 |
   +============+===========+========+=============================================================================================================+
   | project_id | Yes       | String | Project ID. For details about how to obtain it, see :ref:`Project ID and Account ID <projectid_accountid>`. |
   +------------+-----------+--------+-------------------------------------------------------------------------------------------------------------+

Request Parameters
------------------

.. table:: **Table 2** Request header parameters

   +--------------+-----------+--------+-------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter    | Mandatory | Type   | Description                                                                                                                         |
   +==============+===========+========+=====================================================================================================================================+
   | workspace    | Yes       | String | DataArts Studio workspace ID. For details about how to obtain it, see :ref:`Instance ID and Workspace ID <dataartsstudio_02_0350>`. |
   +--------------+-----------+--------+-------------------------------------------------------------------------------------------------------------------------------------+
   | X-Auth-Token | Yes       | String | IAM token. For details about how to obtain it, see :ref:`Authentication <dataartsstudio_02_0010>`.                                  |
   +--------------+-----------+--------+-------------------------------------------------------------------------------------------------------------------------------------+

.. table:: **Table 3** Request body parameters

   ========= ========= ============== ==================================
   Parameter Mandatory Type           Description
   ========= ========= ============== ==================================
   [items]   Yes       Array of longs IDs of the instances to be stopped
   ========= ========= ============== ==================================

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 4** Response body parameters

   ========== ====== =================================================
   Parameter  Type   Description
   ========== ====== =================================================
   error_code String Error code.
   error_msg  String Error message
   data       Object Data content, which can be an object or an array.
   ========== ====== =================================================

**Status code: 400**

.. table:: **Table 5** Response body parameters

   ========== ====== =================================================
   Parameter  Type   Description
   ========== ====== =================================================
   error_code String Error code.
   error_msg  String Error message
   data       Object Data content, which can be an object or an array.
   ========== ====== =================================================

**Status code: 406**

.. table:: **Table 6** Response body parameters

   ========== ====== =================================================
   Parameter  Type   Description
   ========== ====== =================================================
   error_code String Error code.
   error_msg  String Error message
   data       Object Data content, which can be an object or an array.
   ========== ====== =================================================

**Status code: 500**

.. table:: **Table 7** Response body parameters

   ========== ====== =================================================
   Parameter  Type   Description
   ========== ====== =================================================
   error_code String Error code.
   error_msg  String Error message
   data       Object Data content, which can be an object or an array.
   ========== ====== =================================================

Example Requests
----------------

Stop instances whose IDs are 1317151269261262848 and 1317151258234322945.

.. code-block:: text

   POST https://{endpoint}/v2/{project_id}/quality/instances/batch-stop

   [ 1317151269261262848, 1317151258234322945 ]

Example Responses
-----------------

**Status code: 200**

The API call is successful. **InstanceVO** is returned.

.. code-block::

   {
     "error_code" : "DLG.2700",
     "error_msg" : "Successful."
   }

Status Codes
------------

=========== =======================================================
Status Code Description
=========== =======================================================
200         The API call is successful. **InstanceVO** is returned.
400         BadRequest
406         NOT ACCEPTABLE
500         INTERNAL SERVER ERROR
=========== =======================================================
