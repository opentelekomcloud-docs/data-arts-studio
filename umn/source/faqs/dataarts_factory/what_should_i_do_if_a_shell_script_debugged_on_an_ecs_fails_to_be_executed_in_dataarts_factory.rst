:original_name: dataartsstudio_03_0624.html

.. _dataartsstudio_03_0624:

What Should I Do If a Shell Script Debugged on an ECS Fails to Be Executed in DataArts Factory?
===============================================================================================

Symptom
-------

A shell script that has been debugged on an ECS fails to be executed in DataArts Factory.

The script is used to connect to GaussDB(DWS) through gsql to query the number of data rows in a database table.

Debugging result on an ECS

|image1|

Execution result of script in DataArts Factory


.. figure:: /_static/images/en-us_image_0000002586392937.png
   :alt: **Figure 1** Script execution result

   **Figure 1** Script execution result

Solution
--------

Add the following two commands:

.. code-block::

   export LD_LIBRARY_PATH=/usr/local/dws_client_8.1.x_x64/lib:${LD_LIBRARY_PATH}
   export PATH=/usr/local/dws_client_8.1.x_x64/bin:${PATH}

**/usr/local/dws_client_8.1.x_x64** is the path where the GaussDB(DWS) client is installed.

.. |image1| image:: /_static/images/en-us_image_0000002555713338.png
