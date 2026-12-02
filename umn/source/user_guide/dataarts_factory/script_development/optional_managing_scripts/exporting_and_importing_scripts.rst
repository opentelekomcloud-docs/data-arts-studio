:original_name: dataartsstudio_01_0428.html

.. _dataartsstudio_01_0428:

Exporting and Importing Scripts
===============================

Exporting Specified Scripts
---------------------------

You can export one or more script files from the script directory. The exported files store the latest content in the development state.

#. Log in to the DataArts Studio console by following the instructions in :ref:`Accessing the DataArts Studio Instance Console <dataartsstudio_01_0001>`.

#. On the DataArts Studio console, locate a workspace and click **DataArts Factory**.

#. In the left navigation pane of DataArts Factory, choose **Data Development** > **Develop Script**.

#. Click |image1| in the script directory and select **Show Check Box**.

#. Select scripts, click |image2|, and select . After the export is successful, you can obtain the exported .zip file.


   .. figure:: /_static/images/en-us_image_0000002555876268.png
      :alt: **Figure 1** Selecting and exporting specified scripts

      **Figure 1** Selecting and exporting specified scripts

#. In the displayed **Export Script** dialog box, set **Export Status** and click **OK**.


   .. figure:: /_static/images/en-us_image_0000002586396237.png
      :alt: **Figure 2** Exporting scripts

      **Figure 2** Exporting scripts

Exporting Workspace Scripts
---------------------------

.. note::

   The **Export Workspace Script** option is available only if **Job/Script Change Management** is enabled on the **Default Configuration** page.

You can export a file that contains changed scripts in the workspace. A maximum of 10,000 scripts can be exported.

#. Log in to the DataArts Studio console by following the instructions in :ref:`Accessing the DataArts Studio Instance Console <dataartsstudio_01_0001>`.

#. On the DataArts Studio console, locate a workspace and click **DataArts Factory**.

#. In the left navigation pane of DataArts Factory, choose **Data Development** > **Develop Script**.

#. Click |image3| and select **Export Workspace Script**. After the export is successful, you can obtain the exported .zip file.


   .. figure:: /_static/images/en-us_image_0000002586556169.png
      :alt: **Figure 3** Selecting Export Workspace Script

      **Figure 3** Selecting Export Workspace Script

#. In the displayed **Export Script** dialog box, set **Export Status** and click **OK**.


   .. figure:: /_static/images/en-us_image_0000002586396231.png
      :alt: **Figure 4** Exporting scripts

      **Figure 4** Exporting scripts

Importing Scripts
-----------------

This function is available only if the OBS service is available. If OBS is unavailable, scripts can be imported from the local PC.

You can import one or more script files in the script directory. After a job is imported, the content in the development state is overwritten and a new version is automatically submitted.

#. Log in to the DataArts Studio console by following the instructions in :ref:`Accessing the DataArts Studio Instance Console <dataartsstudio_01_0001>`.

#. On the DataArts Studio console, locate a workspace and click **DataArts Factory**.

#. In the left navigation pane of DataArts Factory, choose **Data Development** > **Develop Script**.

#. Click |image4| and select **Import Script**. In the displayed dialog box, select the file to import and set **Duplicate Name Policy** and **Import Status**.

   .. note::

      If you select **Overwrite** for **Duplicate Name Policy** but the hard lock policy is used and the script is locked by another user, the overwriting will fail. For details about soft and hard lock policies, see :ref:`Configuring the Hard and Soft Lock Policy <dataartsstudio_01_04501__section140018355442>`.

      To import scripts from a workspace, enable the corresponding parameter described in :ref:`Job/Script Change Management <dataartsstudio_01_04501__section375164516215>`. The default value is **No**, and **Import Workspace Script** is not displayed.


   .. figure:: /_static/images/en-us_image_0000002586556179.png
      :alt: **Figure 5** Importing scripts

      **Figure 5** Importing scripts

#. Click **Next**.

.. |image1| image:: /_static/images/en-us_image_0000002555715316.png
.. |image2| image:: /_static/images/en-us_image_0000002555715316.png
.. |image3| image:: /_static/images/en-us_image_0000002586396235.png
.. |image4| image:: /_static/images/en-us_image_0000002555715316.png
