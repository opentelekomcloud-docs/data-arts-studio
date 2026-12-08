:original_name: ReStartTask.html

.. _ReStartTask:

Rerunning a Quality Job or Comparison Job
=========================================

Function
--------

This API is used to rerun a data quality job or comparison job.

Calling Method
--------------

For details, see :ref:`Calling APIs <making_request>`.

URI
---

POST /v2/{project_id}/quality/instances/restart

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

   +-----------+-----------+---------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter | Mandatory | Type    | Description                                                                                                                                                                             |
   +===========+===========+=========+=========================================================================================================================================================================================+
   | rule_type | No        | Integer | Job type. Value **1** indicates a quality job and value **2** indicates a comparison job.                                                                                               |
   +-----------+-----------+---------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | rule_id   | No        | String  | Job ID. You can obtain it by calling the API for :ref:`obtaining the quality job list <listqualitytask>` or the API for :ref:`obtaining the comparison job list <listconsistencytask>`. |
   +-----------+-----------+---------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 4** Response body parameters

   +-------------+--------+--------------------------------------------------------------------------------------------------------------+
   | Parameter   | Type   | Description                                                                                                  |
   +=============+========+==============================================================================================================+
   | instance_id | String | Instance ID. You can obtain it by calling the API for :ref:`obtaining the quality job list <listinstances>`. |
   +-------------+--------+--------------------------------------------------------------------------------------------------------------+

**Status code: 400**

.. table:: **Table 5** Response body parameters

   +------------+--------+---------------------------------------------------------------------------------------------------+
   | Parameter  | Type   | Description                                                                                       |
   +============+========+===================================================================================================+
   | error_code | String | Error code, for example, **DQC.0000** which indicates that the request was successfully processed |
   +------------+--------+---------------------------------------------------------------------------------------------------+
   | error_msg  | String | Error message                                                                                     |
   +------------+--------+---------------------------------------------------------------------------------------------------+

**Status code: 500**

.. table:: **Table 6** Response body parameters

   +------------+--------+---------------------------------------------------------------------------------------------------+
   | Parameter  | Type   | Description                                                                                       |
   +============+========+===================================================================================================+
   | error_code | String | Error code, for example, **DQC.0000** which indicates that the request was successfully processed |
   +------------+--------+---------------------------------------------------------------------------------------------------+
   | error_msg  | String | Error message                                                                                     |
   +------------+--------+---------------------------------------------------------------------------------------------------+

Example Requests
----------------

Rerun a quality job.

.. code-block:: text

   POST https://{endpoint}/v2/{project_id}/quality/instances/restart

   {
     "rule_type" : 1,
     "rule_id" : "1440764172232392705"
   }

Example Responses
-----------------

None

Status Codes
------------

=========== =====================
Status Code Description
=========== =====================
200         Success
400         BadRequest
500         INTERNAL SERVER ERROR
=========== =====================
