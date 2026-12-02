:original_name: dataartsstudio_01_0115.html

.. _dataartsstudio_01_0115:

Creating a DataArts Studio Instance
===================================

Context
-------

Only users with the **DARTS Administrator** or **Tenant Administrator** permission can create DataArts Studio instances or incremental packages. To allow users to create instances or incremental packages, you must grant the required permissions to them.

.. note::

   Users with **Tenant Administrator** permissions can perform all operations except IAM user management. For security purposes, you are not advised to grant **Tenant Administrator** permissions to IAM users.

Prerequisites
-------------

You have obtained a VPC, subnet, and security group. You can also apply for them when you create a DataArts Studio instance.

Creating a DataArts Studio Basic Package
----------------------------------------

#. On the DataArts Studio console, click **create Instance**. The page on which you can create a DataArts Studio instance is displayed.

   Only users with the **DARTS Administrator** or **Tenant Administrator** permission can create DataArts Studio instances or incremental packages. To allow users to create instances or incremental packages, you must grant the required permissions to them.

   .. note::

      Users with **Tenant Administrator** permissions can perform all operations except IAM user management. For security purposes, you are not advised to grant **Tenant Administrator** permissions to IAM users.

#. On the displayed page, set the parameters listed in :ref:`Table 1 <dataartsstudio_01_0115__en-us_topic_0196002071_table19841917172111>`.

   .. _dataartsstudio_01_0115__en-us_topic_0196002071_table19841917172111:

   .. table:: **Table 1** DataArts Studio instance parameters

      +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter             | Example Value         | Description                                                                                                                                                                                                                                                                                                                                    |
      +=======================+=======================+================================================================================================================================================================================================================================================================================================================================================+
      | Region                | N/A                   | Region where the instance resides. Resources in different regions cannot communicate with each other.                                                                                                                                                                                                                                          |
      +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Enterprise Project    | default               | Enterprise project associated with the default workspace of the DataArts Studio instance.                                                                                                                                                                                                                                                      |
      |                       |                       |                                                                                                                                                                                                                                                                                                                                                |
      |                       |                       | This parameter is available only when an enterprise project has been created. If you want to connect the DataArts Studio instance to an instance of another cloud service, such as DWS, MRS, and RDS, ensure that the enterprise project of the DataArts Studio instance's workspace is the same as that of the target cloud service instance. |
      |                       |                       |                                                                                                                                                                                                                                                                                                                                                |
      |                       |                       | -  You can create only one DataArts Studio instance for an enterprise project.                                                                                                                                                                                                                                                                 |
      |                       |                       | -  If you want to enable communication between DataArts Studio and another cloud service, ensure that the enterprise project of DataArts Studio is the same as that of the target cloud service.                                                                                                                                               |
      |                       |                       |                                                                                                                                                                                                                                                                                                                                                |
      |                       |                       | .. note::                                                                                                                                                                                                                                                                                                                                      |
      |                       |                       |                                                                                                                                                                                                                                                                                                                                                |
      |                       |                       |    If the enterprise project function is not enabled, only one DataArts Studio instance can be created for each IAM project.                                                                                                                                                                                                                   |
      +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Instance Name         | DataArtsStudio-test   | Name of the DataArts Studio instance. After the instance is created, its name cannot be changed. Only letters, digits, hyphens (-), and underscores (_) are allowed.                                                                                                                                                                           |
      +-----------------------+-----------------------+------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

#. Confirm the settings and click **create Now**.
