:original_name: dataartsstudio_03_0038.html

.. _dataartsstudio_03_0038:

What Should I Do If Error Message "ru.yandex.clickhouse.except.ClickHouseUnknownException: ClickHouse exception, code: 1002, host: xxx failed to respond" Is Displayed When ClickHouse Is the Source?
=====================================================================================================================================================================================================

Symptom
-------

There is an offline data migration job with ClickHouse as the source. The driver version configured for the data connection is 0.3.1. The following error message is displayed when the job is running: "ru.yandex.clickhouse.except.ClickHouseUnknownException: ClickHouse exception, code: 1002, host: xxx failed to respond".


.. figure:: /_static/images/en-us_image_0000002555872972.png
   :alt: **Figure 1** Error message

   **Figure 1** Error message

Possible Cause
--------------

There is a native problem with the ClickHouse driver, which result in a failure to create a connection in the thread pool.

Solution
--------

Change the driver version from 0.3.1 to 0.4.2 for the data connection.
