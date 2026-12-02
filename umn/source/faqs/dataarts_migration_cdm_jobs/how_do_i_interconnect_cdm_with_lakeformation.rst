:original_name: dataartsstudio_03_0357.html

.. _dataartsstudio_03_0357:

How Do I Interconnect CDM with LakeFormation?
=============================================

.. note::

   Currently, only MRS Hive can be interconnected with LakeFormation.

-  Configuration method for CDM jobs:

   #. When creating a Hive data connection: If you want to interconnect Hive with LakeFormation, select **Yes** for **OBS storage support** and set the OBS AK/SK. Retain the same settings for other parameters as those if you do not want to interconnect Hive with LakeFormation.


      .. figure:: /_static/images/en-us_image_0000002586392843.png
         :alt: **Figure 1** Setting OBS parameters

         **Figure 1** Setting OBS parameters

   #. .. _dataartsstudio_03_0357__li163919719214:

      In attribute configuration, add the **lakeformation.authentication.iam.apig.proxy.endpoint** attribute and obtain its value from MRS.

      a. In the MRS cluster, locate the node where the Guardian component tokenserver is located and log in to the node.


         .. figure:: /_static/images/en-us_image_0000002555872890.png
            :alt: **Figure 2** Locating the node where the Guardian component tokenserver is located

            **Figure 2** Locating the node where the Guardian component tokenserver is located

      b. Locate the **token-server.xml** file (by running the **find / -name token-server.xml** command) and run the **grep proxy token-server.xml** command to query the endpoint value, which is the value of **lakeformation.authentication.iam.apig.proxy.endpoint**.


         .. figure:: /_static/images/en-us_image_0000002586552801.png
            :alt: **Figure 3** Locating the token-server.xml file

            **Figure 3** Locating the token-server.xml file


         .. figure:: /_static/images/en-us_image_0000002555713258.png
            :alt: **Figure 4** Querying the endpoint value

            **Figure 4** Querying the endpoint value

      c. In the attribute configuration, add the **lakeformation.authentication.iam.apig.proxy.endpoint** attribute and set the endpoint value.


         .. figure:: /_static/images/en-us_image_0000002555713244.png
            :alt: **Figure 5** Setting the endpoint value

            **Figure 5** Setting the endpoint value

-  Configuration method for offline jobs:

   #. When creating a Hive data connection: If you want to interconnect Hive with LakeFormation, select **Yes** for **OBS storage support** and set the OBS AK/SK. Retain the same settings for other parameters as those if you do not want to interconnect Hive with LakeFormation.


      .. figure:: /_static/images/en-us_image_0000002586552797.png
         :alt: **Figure 6** Setting OBS parameters

         **Figure 6** Setting OBS parameters

   #. In the attribute configuration, add the **lakeformation.authentication.iam.apig.proxy.endpoint** and **lakeformation.authentication.project.id** attributes. Obtain the value of **lakeformation.authentication.iam.apig.proxy.endpoint** by referring to :ref:`step 2 <dataartsstudio_03_0357__li163919719214>`. Obtain the value of **lakeformation.authentication.project.id** from the personal center, as shown in the following figure.


      .. figure:: /_static/images/en-us_image_0000002555872874.png
         :alt: **Figure 7** Obtaining project.id

         **Figure 7** Obtaining project.id
