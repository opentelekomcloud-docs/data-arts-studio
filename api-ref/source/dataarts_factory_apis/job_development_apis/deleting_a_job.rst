:original_name: dataartsstudio_02_0065.html

.. _dataartsstudio_02_0065:

Deleting a Job
==============

Function
--------

This API is used to delete a job in DataArts Factory. A job that is being scheduled cannot be deleted. To delete such a job, stop it first.

URI
---

-  URI format

   DELETE /v1/{project_id}/jobs/{job_name}

-  Parameter description

   .. table:: **Table 1** URI parameters

      +------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------+
      | Parameter  | Mandatory | Type   | Description                                                                                                           |
      +============+===========+========+=======================================================================================================================+
      | project_id | Yes       | String | Project ID. For details about how to obtain a project ID, see :ref:`Project ID and Account ID <projectid_accountid>`. |
      +------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------+
      | job_name   | Yes       | String | Job name                                                                                                              |
      +------------+-----------+--------+-----------------------------------------------------------------------------------------------------------------------+

   .. table:: **Table 2** Query parameters

      +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------+
      | Parameter       | Mandatory       | Type            | Description                                                                                  |
      +=================+=================+=================+==============================================================================================+
      | approvers       | No              | String          | Approver name.                                                                               |
      |                 |                 |                 |                                                                                              |
      |                 |                 |                 | This parameter is required and indicates the job approver if the review function is enabled. |
      +-----------------+-----------------+-----------------+----------------------------------------------------------------------------------------------+

Request Parameters
------------------

.. table:: **Table 3** Request header parameter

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

.. table:: **Table 4** Parameters

   +-----------------+-----------------+-------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type              | Description                                                                                                                                              |
   +=================+=================+===================+==========================================================================================================================================================+
   | approvers       | No              | List<JobApprover> | Job approver. This parameter is required if the review function is enabled. For details, see :ref:`Table 5 <dataartsstudio_02_0065__table943565132314>`. |
   |                 |                 |                   |                                                                                                                                                          |
   |                 |                 |                   | For details about how to enable and disable the review function, see "Review Center" in *User Guide* in *DataArts Studio Usage Guide*.                   |
   +-----------------+-----------------+-------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _dataartsstudio_02_0065__table943565132314:

.. table:: **Table 5** Approver attributes

   ============ ========= ====== =============
   Parameter    Mandatory Type   Description
   ============ ========= ====== =============
   approverName Yes       String Approver name
   ============ ========= ====== =============

Response Parameters
-------------------

None.

Example Request
---------------

.. code-block:: text

   DELETE /v1/b384b9e9ab9b4ee8994c8633aabc9505/jobs/joba

Delete a job when the review function is enabled.

.. code-block:: text

   DELETE /v1/b384b9e9ab9b4ee8994c8633aabc9505/jobs/joba
   {
     "approvers": [
       {
         "approverName": "userName1"
       },
       {
         "approverName": "userName2"
       }
     ]
   }

Example Response
----------------

-  Response

   HTTP status code 204

-  Failure response

   HTTP status code 400

   .. code-block::

      {
          "error_code":"DLF.30100",
          "error_msg":"The job does not exists."
      }

Status Codes
------------

See :ref:`Status Codes <dataartsstudio_02_0310>`.
