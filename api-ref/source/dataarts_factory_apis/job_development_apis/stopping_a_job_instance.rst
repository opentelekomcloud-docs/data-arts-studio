:original_name: dataartsstudio_02_0066.html

.. _dataartsstudio_02_0066:

Stopping a Job Instance
=======================

Function
--------

This API is used to stop a specific job instance. A job instance can be stopped only when it is in the running state.

URI
---

-  URI format

   POST /v1/{project_id}/jobs/{job_name}/instances/{instance_id}/stop

-  Parameter description

   .. table:: **Table 1** URI parameters

      +-------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------+
      | Parameter   | Mandatory | Type   | Description                                                                                                           |
      +=============+===========+========+=======================================================================================================================+
      | project_id  | Yes       | String | Project ID. For details about how to obtain a project ID, see :ref:`Project ID and Account ID <projectid_accountid>`. |
      +-------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------+
      | job_name    | Yes       | String | Job name                                                                                                              |
      +-------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------+
      | instance_id | Yes       | Long   | Job instance ID. For details about how to obtain it, see :ref:`Viewing a Job Instance List <dataartsstudio_02_0094>`. |
      +-------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------+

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

None.

Example Request
---------------

.. code-block:: text

   POST /v1/b384b9e9ab9b4ee8994c8633aabc9505/jobs/job_batch/instances/34765/stop

Example Response
----------------

-  Success response

   HTTP status code 204

-  Failure response

   HTTP status code 400

   .. code-block::

      {
          "error_code":"DLF.30137",
          "error_msg":"Job instance does not exist."
      }
