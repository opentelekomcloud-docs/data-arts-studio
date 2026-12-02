:original_name: dataartsstudio_03_0400.html

.. _dataartsstudio_03_0400:

Why Does the Execution of an RDS SQL Statement Fail and Why Is an Error Reported Indicating that hll Does Not Exist?
====================================================================================================================

Symptom
-------

An RDS SQL statement fails to be executed and an error is reported indicating that hll does not exist. The job can run successfully.

Solution
--------

By default, the hll plug-in is created in the public schema. The SQL statement must contain the schema to which the hll belongs.
