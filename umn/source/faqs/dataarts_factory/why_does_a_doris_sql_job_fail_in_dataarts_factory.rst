:original_name: dataartsstudio_03_0627.html

.. _dataartsstudio_03_0627:

Why Does a Doris SQL Job Fail in DataArts Factory?
==================================================

Symptom
-------

A Doris SQL job fails to be scheduled but can be manually executed in DataArts Factory.


.. figure:: /_static/images/en-us_image_0000002586392575.png
   :alt: **Figure 1** Execution history

   **Figure 1** Execution history


.. figure:: /_static/images/en-us_image_0000002586552521.png
   :alt: **Figure 2** Run logs

   **Figure 2** Run logs

Solution
--------

When writing Doris SQL code, only **--** (single-line comments) and **/\* \*/** (block comments) are supported. The **#** comment style is not supported. If you use **#**, the job will fail due to SQL syntax errors.

+-----------------+-------------------+---------------------------------------------------------------------------------+-----------------------------+
| Comment Style   | Doris SQL Support | Usage Recommendation                                                            | Syntax Example              |
+=================+===================+=================================================================================+=============================+
| **--**          | Supported         | Recommended for single-line explanations.                                       | .. code-block::             |
|                 |                   |                                                                                 |                             |
|                 |                   |                                                                                 |    -- Query user data.      |
|                 |                   |                                                                                 |    SELECT * FROM user_info; |
+-----------------+-------------------+---------------------------------------------------------------------------------+-----------------------------+
| **/\* \*/**     | Supported         | Suitable for multi-line descriptions or temporarily commenting out code blocks. | .. code-block::             |
|                 |                   |                                                                                 |                             |
|                 |                   |                                                                                 |    /* Query user data. */   |
|                 |                   |                                                                                 |    SELECT * FROM user_info; |
+-----------------+-------------------+---------------------------------------------------------------------------------+-----------------------------+
| **#**           | Not supported     | Will cause job failure; must be replaced with one of the above two styles.      | ``-``                       |
+-----------------+-------------------+---------------------------------------------------------------------------------+-----------------------------+
