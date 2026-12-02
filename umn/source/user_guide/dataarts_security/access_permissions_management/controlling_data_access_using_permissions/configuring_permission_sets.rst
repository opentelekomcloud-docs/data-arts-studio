:original_name: dataartsstudio_01_1156.html

.. _dataartsstudio_01_1156:

Configuring Permission Sets
===========================

In data access permission management, permissions are usually classified into multiple levels of permissions, such as those for level-1, level-2, and level-3 departments. DataArts Security provides a top-down hierarchical mode for data permission management. You can configure the maximum permissions in the workspace through a workspace permission set. Then, you can split the workspace permission set into permission sets for refined permission management.

A permission set directly associates users and permissions. A workspace permission set is special as it has no parent permission set. It defines the permissions for the entire workspace. Each child permission set defined in the workspace permission set has a parent permission set, and the permissions of a child permission set are a subset of its parent permission set's permissions.

Both a workspace permission set and a permission set directly associate users with permissions, but they differ in the following aspects:

-  A workspace permission set is a top-level permission set that has no parent permission set. Generally, you only need to create one workspace permission set for each workspace. However, a permission set must be associated with a parent permission set, which can be a workspace permission set or another permission set. You can create multiple permission sets to associate users with different permissions in different scenarios.
-  A workspace permission set mainly determines the permissions of a workspace, while a permission set is mainly used to manage permissions. A workspace permission set does not require permission synchronization and cannot be associated with roles. A permission set supports permission synchronization, which can be used for permission management, though associating a permission set with roles for permission management is more recommended.

This section describes how to manage permissions through :ref:`Creating a Permission Set <dataartsstudio_01_1156__en-us_topic_0000001629912496_section131605267507>` and :ref:`Configuring the Permission Set <dataartsstudio_01_1156__en-us_topic_0000001629912496_section149532211172>`. In practice, you are advised to manage permissions based on :ref:`Configuring Roles <dataartsstudio_01_1157>`.

Prerequisites
-------------

-  You have configured a workspace permission set. For details, see :ref:`Configuring Workspace Permission Sets <dataartsstudio_01_1155>`.
-  Metadata of tables has been collected in DataArts Catalog through a :ref:`metadata collection task <dataartsstudio_01_0804>` if you want to view the metadata of databases, tables, and fields in data connections during permission configuration.

Constraints
-----------

-  Only the DARTS Administrator, Tenant Administrator, data security administrator, and the administrator of the parent permission set can create, modify, and synchronize permission sets. The permission set administrator can synchronize workspace permission sets. Other common users cannot perform these operations.

-  Permission sets can only be used to manage permissions for DLI, MRS Hive, DWS and MRS HetuEngine.

-  You are advised to configure either Hetu permissions or Hetu permission synchronization. Do not use the two permission management modes for the same Hetu catalog. If the Hetu permissions in the permission set are inconsistent with those in Hetu permission synchronization, the permissions will overwrite each other.

-  In some cases, a child permission set may contain more permissions than its parent permission set. For example, this may occur if a permission record is configured for a child permission set and then deleted from the parent permission set, because cascading deletion of permissions is not supported.

-  After a permission set is configured, permission management does not take effect immediately. Instead, you need to synchronize the permission set to the data source for permission management to take effect.

   Role management provides more intuitive and powerful permission management capabilities based on permission sets. Generally, you do not need to synchronize permission sets except for DLI data sources. You are advised to manage permissions based on :ref:`Configuring Roles <dataartsstudio_01_1157>`. To synchronize permission sets, pay attention to the following restrictions:

   -  During authorization, the name of the object to be authorized (database, table, or column name) can contain only digits, letters, underscores (_), hyphens (-), and wildcards (*).

   -  DWS permission sets are used only to determine the permission scope. Only role permissions can be synchronized. Permissions of user groups and users cannot be synchronized. To make DWS permissions take effect, you must configure roles. For details, see :ref:`Configuring Roles <dataartsstudio_01_1157>`.

   -  DWS permission sets can be used to grant permissions of a specified database or schema. The asterisk (*) cannot be used as a wildcard character. Wildcard characters are supported for tables or columns. For example, if you want to grant permissions to all tables in a schema, enter **\*** for the data tables.

   -  If a DWS permission set is used to grant a user the permissions of all tables in a schema of the DWS data source (that is, the data tables are set to \*), the user has permissions on all tables in the schema. Due to the restrictions of DWS permissions, these permissions are applicable only to the current table. This user has no permissions on the tables (future tables) created after permission synchronization. In this case, the administrator must manually synchronize permissions of the role or permission set so that the user has permissions on future tables.

      To avoid manually synchronizing the permissions on future tables, you can configure the users for creating future tables in a specified schema. When these users create future tables in the specified schema, all the users that have full table permissions on the schema in the current instance automatically obtain the permissions on the created future tables.

   -  During DLI permission set synchronization, the custom policies created in IAM are associated with users or user groups. A maximum of 200 custom policies can be created in IAM. Before synchronization, ensure that the quotas are sufficient.

   -  During permission synchronization, you need to configure required permissions for the **dlg_agency**. For details, see :ref:`Authorizing dlg_agency <dataartsstudio_01_1152>`.

-  The current data permission control uses the allowlist mechanism, which adds operation conditions to the users to be authorized without affecting the permissions the users already have. If you only want to make the permissions granted by the data permission control take effect, you need to revoke the original permissions of the users to be authorized. For details, see :ref:`Data Permission Management <dataartsstudio_01_1151__en-us_topic_0000001678748550_section47668147310>`.

   Deleted workspace permission sets are moved to the recycle bin. You can restore them within 30 days. After 30 days, they will be deleted permanently. For details, see :ref:`Managing the Recycle Bin <dataartsstudio_01_1183>`.

-  During script execution and job testing in DataArts Factory, the MRS or DWS data source uses the account of the data connection for authentication by default. Therefore, permission management still does not take effect during data development. You need to enable fine-grained authentication so that the current user is used for authentication during script execution and job testing in DataArts Factory. In this way, different users have different data permissions, and permission management for roles and permission sets takes effect.

.. _dataartsstudio_01_1156__en-us_topic_0000001629912496_section131605267507:

Creating a Permission Set
-------------------------

#. On the DataArts Studio console, locate a workspace and click **DataArts Security**.

#. In the navigation pane on the left, choose **Access Permission Management** > **Permission Sets**.

#. On the displayed page, click **Create**.


   .. figure:: /_static/images/en-us_image_0000002586397073.png
      :alt: **Figure 1** Creating a permission set

      **Figure 1** Creating a permission set

#. Configure parameters based on :ref:`Table 1 <dataartsstudio_01_1156__en-us_topic_0000001629912496_table1125141919221>` and click **OK**.

   .. _dataartsstudio_01_1156__en-us_topic_0000001629912496_table1125141919221:

   .. table:: **Table 1** Parameters

      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                         |
      +===================================+=====================================================================================================================================================================================================================================================+
      | \*Name                            | Permission set name, which is unique in the instance.                                                                                                                                                                                               |
      |                                   |                                                                                                                                                                                                                                                     |
      |                                   | You should include the meaning of the permission set and avoid meaningless descriptions in the name so that the permission set can be quickly identified.                                                                                           |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | \*Parent Permission Set           | Select a parent permission set, which can be a workspace permission set or another permission set. After you select a parent permission set, the permissions of the current permission set are a subset of the parent permission set's permissions. |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | \*Administrator                   | The administrators are the owners of the permission set and can configure the permissions in the permission set. The administrators can perform the following operations:                                                                           |
      |                                   |                                                                                                                                                                                                                                                     |
      |                                   | -  Permission configuration: Assign data source permissions to the workspace permission set.                                                                                                                                                        |
      |                                   | -  User configuration: Assign permissions in the workspace permission set to users, user groups, or workspace roles.                                                                                                                                |
      |                                   | -  Permission set creation: Create permission sets and roles based on the workspace permission set. The created permission sets do not contain more permissions than the workspace permission set.                                                  |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Description                       | Information to make the permission set easier to be identified                                                                                                                                                                                      |
      +-----------------------------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+


   .. figure:: /_static/images/en-us_image_0000002586397077.png
      :alt: **Figure 2** Parameters for creating a permission set

      **Figure 2** Parameters for creating a permission set

.. _dataartsstudio_01_1156__en-us_topic_0000001629912496_section149532211172:

Configuring the Permission Set
------------------------------

#. On the DataArts Studio console, locate a workspace and click **DataArts Security**.

#. In the navigation pane on the left, choose **Access Permission Management** > **Permission Sets**.

#. Locate a permission set and click its name to go to the details page.

#. In the **Basic Information** area, you can view the name, ID, and administrator of the permission set. For details, see :ref:`Figure 3 <dataartsstudio_01_1156__en-us_topic_0000001629912496_fig495516216713>`.

   .. _dataartsstudio_01_1156__en-us_topic_0000001629912496_fig495516216713:

   .. figure:: /_static/images/en-us_image_0000002586557035.png
      :alt: **Figure 3** Basic information of the permission set

      **Figure 3** Basic information of the permission set

#. On the **Permission Configuration** tab page, **By data** is selected by default. You can select **By permissions**. The configured permissions are the same for **By data** and **By permissions**, and the only difference lies in how the permissions are displayed. You are advised to select **By permissions** for batch authorization.

   -  **By data**: The system allows you to configure permissions for MRS data. You can select the authorized data in the parent permission set. The configured permissions will be automatically synchronized.


      .. figure:: /_static/images/en-us_image_0000002555716216.png
         :alt: **Figure 4** Configuring permissions on the By data page

         **Figure 4** Configuring permissions on the By data page

      When configuring permissions, you can select **Entire DB**, **Entire table**, or **Entire column**, and select the corresponding levels in the data source information to perform a batch authorization. You can also click **Authorization** in the **Operation** column of a data record in the expanded navigation pane to authorize access to the data.

      **Fast mode** and **Show data this role has no permission to** are supported. If **Fast mode** is enabled, metadata of databases, tables, and columns is obtained from DataArts Catalog. Otherwise, metadata is obtained from the data source. If metadata has been collected, you are advised to enable **Fast mode**.

      .. note::

         -  Note that the permissions of databases, tables, and columns are managed by layer. For example, a user who has been granted database permissions does not have the permissions of tables and columns. Table and column permissions must be granted separately.

            For example, if you enter a table name or an asterisk (``*``) as a wildcard during database authorization, you are authorizing the table. If you enter a column name or an asterisk (``*``) as a wildcard character, you are authorizing the column.

         -  During authorization, the name of the object to be authorized (database, table, or column name) can contain only digits, letters, underscores (_), hyphens (-), and wildcards (*).


      .. figure:: /_static/images/en-us_image_0000002586395803.png
         :alt: **Figure 5** Authorization on the By data page

         **Figure 5** Authorization on the By data page

   -  **By permissions**: The system allows you to configure permissions. You can select the authorized data in the parent permission set.

      To configure permissions, click **Add** and select data levels in sequence. You cannot select multiple objects at the same level (such as the database, table, and column) for batch authorization. **Permission Type** cannot be set to **DENY**.

      For DLI, supported resource types include the data column, table, and database. For MRS Hive, supported resource types include the data column, table, database, URL, and UDF. For DWS, supported resource types include the data column, table, schema, database, and logical cluster. For Hetu, supported resource types include the data column, table, schema, and catalog.

      -  If you select **Data Column** for **Resource Type**, you need to configure a database, table, and column to grant permissions to the column.
      -  If you select **Data Table** for **Resource Type**, you need to configure a database and table to grant permissions to the table.
      -  If you select **Schema** for **Resource Type**, you need to configure a database and schema to grant permissions to the schema.
      -  If you select **Database** for **Resource Type**, you need to configure a database to grant permissions to the database.
      -  If you select **Catalog** for **Resource Type**, you need to configure a catalog to grant permissions to the catalog.
      -  If you select **URL** for **Resource Type**, you need to enter a database URL to grant permissions to the OBS path in decoupled storage and compute. If compute and storage are decoupled, the following URL permissions are required for using Hive:

         -  **create + write**: creating databases
         -  **create + read**: creating tables
         -  **write + read**: writing data
         -  **drop + read**: deleting tables

      -  If you select **UDF** for **Resource Type**, you need to configure a database and UDF to control UDF permissions of the Hive data source.
      -  If you select **Logical Clusters** for **Resource Type**, you need to configure a logical cluster to grant permissions to the logical cluster in DWS. The following logical cluster permissions are required:

         -  **create**: allows the creation of tables in sub-clusters.
         -  **usage**: allows access to tables in sub-clusters.
         -  **compute**: allows users with compute permissions to perform elastic computing in sub-clusters.

      .. note::

         -  Note that the permissions of databases, tables, and columns are managed by layer. For example, a user who has been granted database permissions does not have the permissions of tables and columns. Table and column permissions must be granted separately.

            For example, if you enter a table name or an asterisk (``*``) as a wildcard during database authorization, you are authorizing the table. If you enter a column name or an asterisk (``*``) as a wildcard character, you are authorizing the column.

         -  During authorization, the name of the object to be authorized (database, table, or column name) can contain only digits, letters, underscores (_), hyphens (-), and wildcards (*).

         -  When you select **MRS HetuEngine** for **Data Source Type**, the fast mode is not supported. Before using Hetu, you must enable Ranger authentication in MRS. To assign Hetu permissions to a user in the permission set, you must add the user to the **hetuuser** user group in MRS. Otherwise, the user cannot execute Hetu SQL statements.

      After configuring permissions, you can edit, synchronize, or delete them.


      .. figure:: /_static/images/en-us_image_0000002586555783.png
         :alt: **Figure 6** Configuring permissions on the By permissions page

         **Figure 6** Configuring permissions on the By permissions page

      The resource content varies depending on the data source type and resource type.

      .. table:: **Table 2** Resource content displayed for different resource and data source types

         +-----------------------+--------------------------------+----------------------------------------+
         | Resource Type         | Data Source Type               | Resource Content                       |
         +=======================+================================+========================================+
         | Data column           | DLI, HIVE, DWS, and HETUENGINE | DWS: database.schema.table.column      |
         |                       |                                |                                        |
         |                       |                                | DLI/HIVE: database.table.column        |
         |                       |                                |                                        |
         |                       |                                | HETUENGINE:catalog.schema.table.column |
         +-----------------------+--------------------------------+----------------------------------------+
         | Table                 | DLI, HIVE, DWS, and HETUENGINE | DWS: database.schema.table             |
         |                       |                                |                                        |
         |                       |                                | DLI/HIVE: database.table               |
         |                       |                                |                                        |
         |                       |                                | HETUENGINE:catalog.schema.table        |
         +-----------------------+--------------------------------+----------------------------------------+
         | Schema                | DWS and HETUENGINE             | DWS: database.schema                   |
         |                       |                                |                                        |
         |                       |                                | HETUENGINE:catalog.schema              |
         +-----------------------+--------------------------------+----------------------------------------+
         | Database              | DLI, HIVE and DWS              | DLI/HIVE/DWS: database                 |
         +-----------------------+--------------------------------+----------------------------------------+
         | Catalog               | HETUENGINE                     | catalog                                |
         +-----------------------+--------------------------------+----------------------------------------+
         | URL                   | HIVE                           | url                                    |
         +-----------------------+--------------------------------+----------------------------------------+
         | UDF (function)        | HIVE                           | database.function                      |
         +-----------------------+--------------------------------+----------------------------------------+
         | Logical cluster       | DWS                            | logiccluster                           |
         +-----------------------+--------------------------------+----------------------------------------+

#. **User Configuration**: On the permission set details page, click the **User Configuration** tab.

   On this page, you can associate the permissions configured on the **Permission Configuration** page with users. Click **Add** and select **User** or **User group** (**Workspace role** is unavailable currently) to add users to the permission set. You can select users or user groups that have been added to the workspace.

   .. note::

      When adding users or user groups based on the data source user type, you need to select target users from all users and user groups of the selected MRS cluster. After MRS users and user groups are configured, their permissions will be synchronized to all clusters in the current permission set. Therefore, ensure that the data source users exist in all clusters in the current permission set. Otherwise, the user permissions synchronization will fail.


   .. figure:: /_static/images/en-us_image_0000002586395821.png
      :alt: **Figure 7** User Configuration

      **Figure 7** User Configuration

#. **Child Permission Sets**: On the permission set details page, click the **Child Permission Sets** tab.

   On this page, you can view the child permission sets of the current permission set.


   .. figure:: /_static/images/en-us_image_0000002555716220.png
      :alt: **Figure 8** View child permission sets

      **Figure 8** View child permission sets

#. **Log**: On the permission set details page, click the **Log** tab.

   On this page, you can view the log details if permission synchronization fails. The system deletes logs generated 30 days ago at 00:00 every day.


   .. figure:: /_static/images/en-us_image_0000002586395811.png
      :alt: **Figure 9** Viewing logs

      **Figure 9** Viewing logs

#. After the permission set is configured, it does not take effect immediately. You need to manually synchronize the permission set to the data source for permission management to take effect. For details, see :ref:`Synchronizing Permission Sets <dataartsstudio_01_1156__en-us_topic_0000001629912496_section11218546133410>`.

   Role management provides more intuitive and powerful permission management capabilities based on permission sets. Generally, you do not need to synchronize workspace permission sets. In practice, you are advised to manage permissions based on :ref:`Configuring Roles <dataartsstudio_01_1157>`.

.. _dataartsstudio_01_1156__en-us_topic_0000001629912496_section11218546133410:

Related Operations
------------------

-  Synchronizing permission sets: Permission sets take effect only after they are synchronized to the data source. Role management provides more intuitive and powerful permission management capabilities based on permission sets. Generally, you do not need to synchronize permission sets. In practice, you are advised to manage permissions based on :ref:`Configuring Roles <dataartsstudio_01_1157>`.

   To synchronize a permission set, click **Synchronize** in the **Operation** column of the permission set on the **Permission Sets** page. To synchronize multiple permission sets, select them and click **Synchronize** above the list.

-  Editing a permission set: On the **Permission Sets** page, click **Edit** in the **Operation** column of a permission set. You can change the name, administrator, and description of the permission set.

-  Deleting permission sets: On the **Permission Sets** page, click **Delete** in the **Operation** column of a permission set. In the displayed dialog box, confirm the permission set to delete and click **Yes**. To delete multiple permission sets, select them and click **Delete** above the list.

   Permission sets for which permissions, users, or child permission sets have been configured cannot be deleted. To delete such permission sets, delete the configurations first.

   .. note::

      Deleted permission sets are moved to the recycle bin. You can restore them within 30 days. After 30 days, they will be deleted permanently. For details, see :ref:`Managing the Recycle Bin <dataartsstudio_01_1183>`.
