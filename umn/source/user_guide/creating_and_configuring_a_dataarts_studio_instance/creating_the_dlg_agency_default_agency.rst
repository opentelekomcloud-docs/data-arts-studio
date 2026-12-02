:original_name: dataartsstudio_01_0146.html

.. _dataartsstudio_01_0146:

Creating the dlg_agency (Default Agency)
========================================

dlg_agency is the default agency of DataArts Studio. It has permissions of DLI, OBS, DWS, SMN, and MRS. DataArts Studio interacts with these cloud services. A cloud service agency is required for delegating permissions to DataArts Studio so that DataArts Studio can use these cloud services.

Notes and Constraints
---------------------

-  Only users with **Security Administrator** permissions can create cloud service agencies. Cloud service agencies allow DataArts Studio to perform operations such as task scheduling and resource O&M on other cloud services on your behalf.
-  DataArts Security requires more permissions of cloud services, which are not included in the default permissions of the dlg_agency. Before using DataArts Security, you need to grant required permissions to the dlg_agency by referring to :ref:`Authorizing dlg_agency <dataartsstudio_01_1152>`.

Prerequisites
-------------

You have created an account.


Creating the dlg_agency Default Agency
--------------------------------------

#. Log in to the cloud console as the security administrator.

#. In the upper left corner of the console, click |image1| and choose to access the DataArts Studio console.

#. If there is no dlg_agency, a dialog box is displayed, prompting you to authorize the listed services. Select required services and click **Authorize**. The system automatically creates the dlg_agency. After the authorization is complete, this dialog box will not be displayed when you access the DataArts Studio console homepage next time.

   Cloud service agencies include permissions related to DWS, MRS, RDS, OBS, SMN, and KMS. You can access the **Agencies** page on the IAM console to view the agency scope. You do not need to apply for an agency for users. The agency of the account is used.

   .. note::

      -  Only users with **Security Administrator** permissions can create cloud service agencies. Cloud service agencies allow DataArts Studio to perform operations such as task scheduling and resource O&M on other cloud services on your behalf.
      -  You are advised to select all related services. If you select only some services, the system will not display a dialog box for you to authorize the remaining services in the future. Then you may encounter errors due to insufficient agency permissions.

.. |image1| image:: /_static/images/en-us_image_0000002586397675.png
