:original_name: ShowBizMetricById.html

.. _ShowBizMetricById:

Viewing Indicator Details
=========================

Function
--------

This API is used to view indicator details by ID.

Calling Method
--------------

For details, see :ref:`Calling APIs <making_request>`.

URI
---

GET /v2/{project_id}/design/biz-metrics/{id}

.. table:: **Table 1** Path Parameters

   +------------+-----------+--------+-------------------------------------------------------------------------------------------------------------------------+
   | Parameter  | Mandatory | Type   | Description                                                                                                             |
   +============+===========+========+=========================================================================================================================+
   | project_id | Yes       | String | Project ID. For details about how to obtain the project ID, see :ref:`Project ID and Account ID <projectid_accountid>`. |
   +------------+-----------+--------+-------------------------------------------------------------------------------------------------------------------------+
   | id         | Yes       | String | Entity ID, which is a string                                                                                            |
   +------------+-----------+--------+-------------------------------------------------------------------------------------------------------------------------+

.. table:: **Table 2** Query Parameters

   ========= ========= ======= ======================================
   Parameter Mandatory Type    Description
   ========= ========= ======= ======================================
   latest    No        Boolean Indicates whether to query the latest.
   ========= ========= ======= ======================================

Request Parameters
------------------

.. table:: **Table 3** Request header parameters

   +-----------------+-----------------+-----------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter       | Mandatory       | Type            | Description                                                                                                                                                        |
   +=================+=================+=================+====================================================================================================================================================================+
   | X-Auth-Token    | Yes             | String          | IAM token, which is obtained by calling the IAM API for obtaining a user token (value of X-Subject-Token in the response header).                                  |
   |                 |                 |                 |                                                                                                                                                                    |
   |                 |                 |                 | This field is mandatory for authentication using tokens.                                                                                                           |
   +-----------------+-----------------+-----------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | workspace       | Yes             | String          | Workspace ID. For details about how to obtain the workspace ID, see :ref:`Instance ID and Workspace ID <dataartsstudio_02_0350>`.                                  |
   +-----------------+-----------------+-----------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | X-Project-Id    | No              | String          | Project ID. For details about how to obtain the project ID, see :ref:`Project ID and Account ID <projectid_accountid>`.                                            |
   |                 |                 |                 |                                                                                                                                                                    |
   |                 |                 |                 | This parameter is mandatory for API requests that use AK/SK authentication in multi-project scenarios.                                                             |
   +-----------------+-----------------+-----------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Content-Type    | No              | String          | Default value: application/json;charset=UTF-8                                                                                                                      |
   |                 |                 |                 |                                                                                                                                                                    |
   |                 |                 |                 | This parameter is optional. If the body is available, this parameter is mandatory. If the body is unavailable, you do not need to set this parameter or verify it. |
   +-----------------+-----------------+-----------------+--------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Response Parameters
-------------------

**Status code: 200**

.. table:: **Table 4** Response body parameters

   +-----------+-------------------------------------------------------+----------------------------------------------------------------+
   | Parameter | Type                                                  | Description                                                    |
   +===========+=======================================================+================================================================+
   | data      | :ref:`data <showbizmetricbyid__response_data>` object | data: unified outermost data structure of the returned result. |
   +-----------+-------------------------------------------------------+----------------------------------------------------------------+

.. _showbizmetricbyid__response_data:

.. table:: **Table 5** data

   +-----------+---------------------------------------------------------------------+-------------------------------------------------------------+
   | Parameter | Type                                                                | Description                                                 |
   +===========+=====================================================================+=============================================================+
   | value     | :ref:`BizMetricVO <showbizmetricbyid__response_bizmetricvo>` object | value: unified outer data structure of the returned result. |
   +-----------+---------------------------------------------------------------------+-------------------------------------------------------------+

.. _showbizmetricbyid__response_bizmetricvo:

.. table:: **Table 6** BizMetricVO

   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter             | Type                                                                                        | Description                                                                                                                                                                   |
   +=======================+=============================================================================================+===============================================================================================================================================================================+
   | id                    | String                                                                                      | ID, which is a string. This parameter is mandatory for update and is left empty for creation.                                                                                 |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | name                  | String                                                                                      | Metric name.                                                                                                                                                                  |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | code                  | String                                                                                      | Indicator code, which is read-only.                                                                                                                                           |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | name_alias            | String                                                                                      | Indicates the indicator alias.                                                                                                                                                |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_type              | String                                                                                      | Business entity type.                                                                                                                                                         |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | Options:                                                                                                                                                                      |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  AGGREGATION_LOGIC_TABLE: summary table                                                                                                                                     |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  ATOMIC_INDEX: atomic metric                                                                                                                                                |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  ATOMIC_METRIC: atomic metric (new)                                                                                                                                         |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  BIZ_CATALOG: process architecture directory                                                                                                                                |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  BIZ_METRIC: service indicator                                                                                                                                              |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  CODE_TABLE: code table                                                                                                                                                     |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  COMMON_CONDITION: general filter                                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  COMPOSITE_METRIC: Compound Metric (new)                                                                                                                                    |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  COMPOUND_METRIC: compound metric                                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  CONDITION_GROUP: restriction group                                                                                                                                         |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DEGENERATE_DIMENSION: degenerate dimension                                                                                                                                 |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DERIVATIVE_INDEX: derivative indicator                                                                                                                                     |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DERIVED_METRIC: derivative indicator (new)                                                                                                                                 |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DIMENSION: dimension                                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DIMENSION_ATTRIBUTE: dimension attribute                                                                                                                                   |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DIMENSION_HIERARCHIES: dimension level                                                                                                                                     |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DIMENSION_LOGIC_TABLE: dimension table                                                                                                                                     |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DIMENSION_TABLE_ATTRIBUTE: dimension attribute                                                                                                                             |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DIRECTORY: directory                                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  FACT_ATTRIBUTE: fact table attribute                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  FACT_DIMENSION: fact table dimension                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  FACT_LOGIC_TABLE: fact table                                                                                                                                               |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  FACT_MEASURE: fact table measurement                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  FUNCTION: function                                                                                                                                                         |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  INFO_ARCH: information architecture (used for modifying themes in batches)                                                                                                 |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  MODEL: model                                                                                                                                                               |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  QUALITY_RULE: quality rule                                                                                                                                                 |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  SECRECY_LEVEL: security level                                                                                                                                              |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  STANDARD_ELEMENT: data standard                                                                                                                                            |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  STANDARD_ELEMENT_TEMPLATE: data standard template                                                                                                                          |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  SUBJECT: theme                                                                                                                                                             |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  Dimension attributes of SUMMARY_DIMENSION_ATTRIBUTE: summary tables                                                                                                        |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  SUMMARY_INDEX: summary table indicator attribute                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  SUMMARY_TIME: time period attribute of the SDR table                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  TABLE_MODEL: relationship model (logical model/physical model)                                                                                                             |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  TABLE_MODEL_ATTRIBUTE: relationship model attribute (logical model/physical model)                                                                                         |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  TABLE_MODEL_LOGIC: logical entity                                                                                                                                          |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  TABLE_TYPE: table type                                                                                                                                                     |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  TAG: tag                                                                                                                                                                   |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  TIME_CONDITION: time restriction                                                                                                                                           |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | status                | String                                                                                      | Release status of an entity. This parameter is read-only and does not need to be set during creation and update.                                                              |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | Options:                                                                                                                                                                      |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DRAFT: draft                                                                                                                                                               |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  PUBLISH_DEVELOPING: to be reviewed                                                                                                                                         |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  PUBLISHED: released                                                                                                                                                        |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  OFFLINE_DEVELOPING: to be reviewed                                                                                                                                         |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  OFFLINE: offline                                                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  REJECT: rejected                                                                                                                                                           |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_catalog_id        | String                                                                                      | ID of the business architecture, which is a string                                                                                                                            |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_catalog_path      | String                                                                                      | Path of the process architecture to which the process belongs. This parameter is read-only.                                                                                   |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | create_by             | String                                                                                      | Creator, which is read-only.                                                                                                                                                  |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | update_by             | String                                                                                      | Updater, which is read-only.                                                                                                                                                  |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | data_origin           | String                                                                                      | Data source.                                                                                                                                                                  |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | unit                  | String                                                                                      | Metering unit.                                                                                                                                                                |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | time_filters          | String                                                                                      | Statistical period (time limit).                                                                                                                                              |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | dimensions            | String                                                                                      | Statistical dimension.                                                                                                                                                        |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | general_filters       | String                                                                                      | Statistical caliber and modifiers.                                                                                                                                            |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | interval_type         | String                                                                                      | Refresh frequency                                                                                                                                                             |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | Enumerated values:                                                                                                                                                            |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  **MINUTE**: every minute                                                                                                                                                   |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  **HOUR**: every hour                                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  **DAY**: every day                                                                                                                                                         |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  **WEEK**: weekly                                                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  **MONTH**: every month                                                                                                                                                     |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  **YEAR**: every year                                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  **REAL_TIME**: real-time                                                                                                                                                   |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  **HALF_HOUR**: every half an hour                                                                                                                                          |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  **QUART**: quarterly                                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  **DOUBLE_WEEK**: every two weeks                                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  **HALF_YEAR**: every half a year                                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  **HALF_DAY**: every half a day                                                                                                                                             |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  **QUARTER_HOUR**: every 15 minutes                                                                                                                                         |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | apply_scenario        | String                                                                                      | Application scenarios                                                                                                                                                         |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | technical_metric      | String                                                                                      | Associated technical metric, which is an ID string                                                                                                                            |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | technical_metric_name | String                                                                                      | Name of the associated technical indicator. This parameter is read-only.                                                                                                      |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | technical_metric_type | String                                                                                      | Business entity type.                                                                                                                                                         |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | Options:                                                                                                                                                                      |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  AGGREGATION_LOGIC_TABLE: summary table                                                                                                                                     |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  ATOMIC_INDEX: atomic metric                                                                                                                                                |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  ATOMIC_METRIC: atomic metric (new)                                                                                                                                         |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  BIZ_CATALOG: process architecture directory                                                                                                                                |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  BIZ_METRIC: service indicator                                                                                                                                              |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  CODE_TABLE: code table                                                                                                                                                     |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  COMMON_CONDITION: general filter                                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  COMPOSITE_METRIC: Compound Metric (new)                                                                                                                                    |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  COMPOUND_METRIC: compound metric                                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  CONDITION_GROUP: restriction group                                                                                                                                         |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DEGENERATE_DIMENSION: degenerate dimension                                                                                                                                 |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DERIVATIVE_INDEX: derivative indicator                                                                                                                                     |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DERIVED_METRIC: derivative indicator (new)                                                                                                                                 |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DIMENSION: dimension                                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DIMENSION_ATTRIBUTE: dimension attribute                                                                                                                                   |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DIMENSION_HIERARCHIES: dimension level                                                                                                                                     |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DIMENSION_LOGIC_TABLE: dimension table                                                                                                                                     |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DIMENSION_TABLE_ATTRIBUTE: dimension attribute                                                                                                                             |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  DIRECTORY: directory                                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  FACT_ATTRIBUTE: fact table attribute                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  FACT_DIMENSION: fact table dimension                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  FACT_LOGIC_TABLE: fact table                                                                                                                                               |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  FACT_MEASURE: fact table measurement                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  FUNCTION: function                                                                                                                                                         |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  INFO_ARCH: information architecture (used for modifying themes in batches)                                                                                                 |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  MODEL: model                                                                                                                                                               |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  QUALITY_RULE: quality rule                                                                                                                                                 |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  SECRECY_LEVEL: security level                                                                                                                                              |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  STANDARD_ELEMENT: data standard                                                                                                                                            |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  STANDARD_ELEMENT_TEMPLATE: data standard template                                                                                                                          |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  SUBJECT: theme                                                                                                                                                             |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  Dimension attributes of SUMMARY_DIMENSION_ATTRIBUTE: summary tables                                                                                                        |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  SUMMARY_INDEX: summary table indicator attribute                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  SUMMARY_TIME: time period attribute of the SDR table                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  TABLE_MODEL: relationship model (logical model/physical model)                                                                                                             |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  TABLE_MODEL_ATTRIBUTE: relationship model attribute (logical model/physical model)                                                                                         |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  TABLE_MODEL_LOGIC: logical entity                                                                                                                                          |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  TABLE_TYPE: table type                                                                                                                                                     |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  TAG: tag                                                                                                                                                                   |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  TIME_CONDITION: time restriction                                                                                                                                           |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | measure               | String                                                                                      | Measurement object.                                                                                                                                                           |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | owner                 | String                                                                                      | Indicator owner.                                                                                                                                                              |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | owner_department      | String                                                                                      | Indicator management department.                                                                                                                                              |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | destination           | String                                                                                      | Set the purpose.                                                                                                                                                              |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | guid                  | String                                                                                      | GUID after asset synchronization. This parameter is read-only.                                                                                                                |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | definition            | String                                                                                      | Indicator definition.                                                                                                                                                         |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | expression            | String                                                                                      | Indicates the calculation formula.                                                                                                                                            |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | remark                | String                                                                                      | Description.                                                                                                                                                                  |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | approval_info         | :ref:`ApprovalVO <showbizmetricbyid__response_approvalvo>` object                           | Approval information. This parameter is read-only. Latest review information about a business object, including the business details, reviewer information, and review time.  |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | new_biz               | :ref:`BizVersionManageVO <showbizmetricbyid__response_bizversionmanagevo>` object           | Service version management. This parameter is read-only.                                                                                                                      |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | create_time           | String                                                                                      | Creation time, which is read-only. The format complies with RFC3339 and is accurate to seconds. The UTC time zone is yyyy-mm-ddTHH:MM:SSZ, for example, 1970-01-01T00:00:00Z. |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | update_time           | String                                                                                      | Update time, which is read-only. The format complies with RFC3339 and is accurate to seconds. The UTC time zone is yyyy-mm-ddTHH:MM:SSZ, for example, 1970-01-01T00:00:00Z.   |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | l1                    | String                                                                                      | Chinese name of the subject area group. This parameter is read-only and does not need to be set when you create or update a subject area group.                               |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | l2                    | String                                                                                      | Chinese name of the subject area. This parameter is read-only and does not need to be set during creation and update.                                                         |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | l3                    | String                                                                                      | Chinese name of the business object. This parameter is read-only and does not need to be set during creation and update.                                                      |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_metric            | String                                                                                      | Synchronization status.                                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | Options:                                                                                                                                                                      |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  NO_NEED: not synchronized                                                                                                                                                  |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  CREATE_SUCCESS: The creation is successful.                                                                                                                                |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  CREATE_FAILED: Creation failed                                                                                                                                             |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  UPDATE_SUCCESS: The update is successful.                                                                                                                                  |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  UPDATE_FAILED: The update fails.                                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  SUMMARY_SUCCESS: overall success                                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  SUMMARY_FAILED: overall failure                                                                                                                                            |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  RUNNING: overall running                                                                                                                                                   |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  OFFLINE: offline                                                                                                                                                           |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | summary_status        | String                                                                                      | Synchronization status.                                                                                                                                                       |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | Options:                                                                                                                                                                      |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  NO_NEED: not synchronized                                                                                                                                                  |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  CREATE_SUCCESS: The creation is successful.                                                                                                                                |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  CREATE_FAILED: Creation failed                                                                                                                                             |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  UPDATE_SUCCESS: The update is successful.                                                                                                                                  |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  UPDATE_FAILED: The update fails.                                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  SUMMARY_SUCCESS: overall success                                                                                                                                           |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  SUMMARY_FAILED: overall failure                                                                                                                                            |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  RUNNING: overall running                                                                                                                                                   |
   |                       |                                                                                             |                                                                                                                                                                               |
   |                       |                                                                                             | -  OFFLINE: offline                                                                                                                                                           |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | self_defined_fields   | Array of :ref:`SelfDefinedFieldVO <showbizmetricbyid__response_selfdefinedfieldvo>` objects | Custom Fields                                                                                                                                                                 |
   +-----------------------+---------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _showbizmetricbyid__response_approvalvo:

.. table:: **Table 7** ApprovalVO

   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter             | Type                  | Description                                                                                                                                     |
   +=======================+=======================+=================================================================================================================================================+
   | id                    | String                | Application ID, which is a string                                                                                                               |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | tenant_id             | String                | Project ID. For details about how to obtain the project ID, see the API path parameter project_id.                                              |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | name_ch               | String                | Chinese name of a service.                                                                                                                      |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | name_en               | String                | English name of a service.                                                                                                                      |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_id                | String                | Business ID, which is a string                                                                                                                  |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_type              | String                | Business entity type.                                                                                                                           |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | Options:                                                                                                                                        |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  AGGREGATION_LOGIC_TABLE: summary table                                                                                                       |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  ATOMIC_INDEX: atomic metric                                                                                                                  |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  ATOMIC_METRIC: atomic metric (new)                                                                                                           |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  BIZ_CATALOG: process architecture directory                                                                                                  |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  BIZ_METRIC: service indicator                                                                                                                |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  CODE_TABLE: code table                                                                                                                       |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  COMMON_CONDITION: general filter                                                                                                             |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  COMPOSITE_METRIC: Compound Metric (new)                                                                                                      |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  COMPOUND_METRIC: compound metric                                                                                                             |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  CONDITION_GROUP: restriction group                                                                                                           |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  DEGENERATE_DIMENSION: degenerate dimension                                                                                                   |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  DERIVATIVE_INDEX: derivative indicator                                                                                                       |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  DERIVED_METRIC: derivative indicator (new)                                                                                                   |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  DIMENSION: dimension                                                                                                                         |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  DIMENSION_ATTRIBUTE: dimension attribute                                                                                                     |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  DIMENSION_HIERARCHIES: dimension level                                                                                                       |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  DIMENSION_LOGIC_TABLE: dimension table                                                                                                       |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  DIMENSION_TABLE_ATTRIBUTE: dimension attribute                                                                                               |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  DIRECTORY: directory                                                                                                                         |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  FACT_ATTRIBUTE: fact table attribute                                                                                                         |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  FACT_DIMENSION: fact table dimension                                                                                                         |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  FACT_LOGIC_TABLE: fact table                                                                                                                 |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  FACT_MEASURE: fact table measurement                                                                                                         |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  FUNCTION: function                                                                                                                           |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  INFO_ARCH: information architecture (used for modifying themes in batches)                                                                   |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  MODEL: model                                                                                                                                 |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  QUALITY_RULE: quality rule                                                                                                                   |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  SECRECY_LEVEL: security level                                                                                                                |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  STANDARD_ELEMENT: data standard                                                                                                              |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  STANDARD_ELEMENT_TEMPLATE: data standard template                                                                                            |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  SUBJECT: theme                                                                                                                               |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  Dimension attributes of SUMMARY_DIMENSION_ATTRIBUTE: summary tables                                                                          |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  SUMMARY_INDEX: summary table indicator attribute                                                                                             |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  SUMMARY_TIME: time period attribute of the SDR table                                                                                         |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  TABLE_MODEL: relationship model (logical model/physical model)                                                                               |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  TABLE_MODEL_ATTRIBUTE: relationship model attribute (logical model/physical model)                                                           |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  TABLE_MODEL_LOGIC: logical entity                                                                                                            |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  TABLE_TYPE: table type                                                                                                                       |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  TAG: tag                                                                                                                                     |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  TIME_CONDITION: time restriction                                                                                                             |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_info              | String                | Serialized service details. The type is string.                                                                                                 |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_info_obj          | Object                | Service details. The type is object.                                                                                                            |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_version           | Integer               | Service version.                                                                                                                                |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_status            | String                | Release status of an entity. This parameter is read-only and does not need to be set during creation and update.                                |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | Options:                                                                                                                                        |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  DRAFT: draft                                                                                                                                 |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  PUBLISH_DEVELOPING: to be reviewed                                                                                                           |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  PUBLISHED: released                                                                                                                          |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  OFFLINE_DEVELOPING: to be reviewed                                                                                                           |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  OFFLINE: offline                                                                                                                             |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  REJECT: rejected                                                                                                                             |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | approval_status       | String                | Service approval status. This parameter is read-only.                                                                                           |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | Options:                                                                                                                                        |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  DEVELOPING: being reviewed                                                                                                                   |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  APPROVED: approved                                                                                                                           |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  REJECT: rejected                                                                                                                             |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  WITHDREW: approval cancellation                                                                                                              |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | approval_type         | String                | Service review type.                                                                                                                            |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | Options:                                                                                                                                        |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  PUBLISH: released                                                                                                                            |
   |                       |                       |                                                                                                                                                 |
   |                       |                       | -  OFFLINE: offline                                                                                                                             |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | submit_time           | String                | Submitted At                                                                                                                                    |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | create_by             | String                | Creator.                                                                                                                                        |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | l1                    | String                | Chinese name of the subject area group. This parameter is read-only and does not need to be set when you create or update a subject area group. |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | l2                    | String                | Chinese name of the subject area. This parameter is read-only and does not need to be set during creation and update.                           |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | l3                    | String                | Chinese name of the business object. This parameter is read-only and does not need to be set during creation and update.                        |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | approval_time         | String                | Review time.                                                                                                                                    |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | approver              | String                | Reviewer.                                                                                                                                       |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | email                 | String                | Email address of the reviewer.                                                                                                                  |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | msg                   | String                | Review information.                                                                                                                             |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+
   | directory_path        | String                | Directory tree.                                                                                                                                 |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------+

.. _showbizmetricbyid__response_bizversionmanagevo:

.. table:: **Table 8** BizVersionManageVO

   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | Parameter             | Type                  | Description                                                                                                                                                                   |
   +=======================+=======================+===============================================================================================================================================================================+
   | id                    | String                | Field ID, which is a string                                                                                                                                                   |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_type              | String                | Business entity type.                                                                                                                                                         |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | Options:                                                                                                                                                                      |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  AGGREGATION_LOGIC_TABLE: summary table                                                                                                                                     |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  ATOMIC_INDEX: atomic metric                                                                                                                                                |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  ATOMIC_METRIC: atomic metric (new)                                                                                                                                         |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  BIZ_CATALOG: process architecture directory                                                                                                                                |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  BIZ_METRIC: service indicator                                                                                                                                              |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  CODE_TABLE: code table                                                                                                                                                     |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  COMMON_CONDITION: general filter                                                                                                                                           |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  COMPOSITE_METRIC: Compound Metric (new)                                                                                                                                    |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  COMPOUND_METRIC: compound metric                                                                                                                                           |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  CONDITION_GROUP: restriction group                                                                                                                                         |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  DEGENERATE_DIMENSION: degenerate dimension                                                                                                                                 |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  DERIVATIVE_INDEX: derivative indicator                                                                                                                                     |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  DERIVED_METRIC: derivative indicator (new)                                                                                                                                 |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  DIMENSION: dimension                                                                                                                                                       |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  DIMENSION_ATTRIBUTE: dimension attribute                                                                                                                                   |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  DIMENSION_HIERARCHIES: dimension level                                                                                                                                     |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  DIMENSION_LOGIC_TABLE: dimension table                                                                                                                                     |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  DIMENSION_TABLE_ATTRIBUTE: dimension attribute                                                                                                                             |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  DIRECTORY: directory                                                                                                                                                       |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  FACT_ATTRIBUTE: fact table attribute                                                                                                                                       |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  FACT_DIMENSION: fact table dimension                                                                                                                                       |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  FACT_LOGIC_TABLE: fact table                                                                                                                                               |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  FACT_MEASURE: fact table measurement                                                                                                                                       |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  FUNCTION: function                                                                                                                                                         |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  INFO_ARCH: information architecture (used for modifying themes in batches)                                                                                                 |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  MODEL: model                                                                                                                                                               |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  QUALITY_RULE: quality rule                                                                                                                                                 |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  SECRECY_LEVEL: security level                                                                                                                                              |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  STANDARD_ELEMENT: data standard                                                                                                                                            |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  STANDARD_ELEMENT_TEMPLATE: data standard template                                                                                                                          |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  SUBJECT: theme                                                                                                                                                             |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  Dimension attributes of SUMMARY_DIMENSION_ATTRIBUTE: summary tables                                                                                                        |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  SUMMARY_INDEX: summary table indicator attribute                                                                                                                           |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  SUMMARY_TIME: time period attribute of the SDR table                                                                                                                       |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  TABLE_MODEL: relationship model (logical model/physical model)                                                                                                             |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  TABLE_MODEL_ATTRIBUTE: relationship model attribute (logical model/physical model)                                                                                         |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  TABLE_MODEL_LOGIC: logical entity                                                                                                                                          |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  TABLE_TYPE: table type                                                                                                                                                     |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  TAG: tag                                                                                                                                                                   |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  TIME_CONDITION: time restriction                                                                                                                                           |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_id                | String                | Business ID, which is a string                                                                                                                                                |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_info              | String                | Business object information.                                                                                                                                                  |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | status                | String                | Release status of an entity. This parameter is read-only and does not need to be set during creation and update.                                                              |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | Options:                                                                                                                                                                      |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  DRAFT: draft                                                                                                                                                               |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  PUBLISH_DEVELOPING: to be reviewed                                                                                                                                         |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  PUBLISHED: released                                                                                                                                                        |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  OFFLINE_DEVELOPING: to be reviewed                                                                                                                                         |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  OFFLINE: offline                                                                                                                                                           |
   |                       |                       |                                                                                                                                                                               |
   |                       |                       | -  REJECT: rejected                                                                                                                                                           |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | biz_version           | Integer               | Service version, which is read-only.                                                                                                                                          |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | create_time           | String                | Creation time, which is read-only. The format complies with RFC3339 and is accurate to seconds. The UTC time zone is yyyy-mm-ddTHH:MM:SSZ, for example, 1970-01-01T00:00:00Z. |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
   | update_time           | String                | Update time, which is read-only. The format complies with RFC3339 and is accurate to seconds. The UTC time zone is yyyy-mm-ddTHH:MM:SSZ, for example, 1970-01-01T00:00:00Z.   |
   +-----------------------+-----------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

.. _showbizmetricbyid__response_selfdefinedfieldvo:

.. table:: **Table 9** SelfDefinedFieldVO

   ========== ======= ====================================
   Parameter  Type    Description
   ========== ======= ====================================
   fd_name_ch String  Chinese name of a user-defined item.
   fd_name_en String  English name of a customized item.
   not_null   Boolean Whether a parameter is mandatory.
   fd_value   String  Attribute value
   ========== ======= ====================================

**Status code: 400**

.. table:: **Table 10** Response body parameters

   +------------+--------+--------------------------------------------------------------------------------------+
   | Parameter  | Type   | Description                                                                          |
   +============+========+======================================================================================+
   | error_code | String | Error code, for example, DS.6000, indicating that the request fails to be processed. |
   +------------+--------+--------------------------------------------------------------------------------------+
   | error_msg  | String | Error message                                                                        |
   +------------+--------+--------------------------------------------------------------------------------------+
   | data       | Object | Returned data information.                                                           |
   +------------+--------+--------------------------------------------------------------------------------------+

**Status code: 401**

.. table:: **Table 11** Response body parameters

   +------------+--------+--------------------------------------------------------------------------------------+
   | Parameter  | Type   | Description                                                                          |
   +============+========+======================================================================================+
   | error_code | String | Error code, for example, DS.6000, indicating that the request fails to be processed. |
   +------------+--------+--------------------------------------------------------------------------------------+
   | error_msg  | String | Error message                                                                        |
   +------------+--------+--------------------------------------------------------------------------------------+
   | data       | Object | Returned data information.                                                           |
   +------------+--------+--------------------------------------------------------------------------------------+

**Status code: 403**

.. table:: **Table 12** Response body parameters

   +------------+--------+--------------------------------------------------------------------------------------+
   | Parameter  | Type   | Description                                                                          |
   +============+========+======================================================================================+
   | error_code | String | Error code, for example, DS.6000, indicating that the request fails to be processed. |
   +------------+--------+--------------------------------------------------------------------------------------+
   | error_msg  | String | Error message                                                                        |
   +------------+--------+--------------------------------------------------------------------------------------+
   | data       | Object | Returned data information.                                                           |
   +------------+--------+--------------------------------------------------------------------------------------+

Example Requests
----------------

This API is used to query service indicator details based on the service indicator ID.

.. code-block:: text

   GET https://{endpoint}/v2/{project_id}/design/biz-metrics/1231249989901135872

Example Responses
-----------------

**Status code: 200**

This operation is successful, and the returned data is BizMetricVO details.

.. code-block::

   {
     "data" : {
       "value" : {
         "id" : "1231249989901135872",
         "name" : "test_update_biz_metrics",
         "code" : "ZB000001",
         "name_alias" : "",
         "biz_type" : null,
         "status" : "DRAFT",
         "biz_catalog_id" : "1200479561188536320",
         "biz_catalog_path" : "aaa001",
         "create_by" : "test_user",
         "update_by" : "test_user",
         "data_origin" : "",
         "unit" : "",
         "time_filters" : "Monthly",
         "dimensions" : "test_czh_0305_001",
         "general_filters" : "",
         "interval_type" : "HOUR",
         "apply_scenario" : "",
         "technical_metric" : null,
         "technical_metric_name" : null,
         "technical_metric_type" : null,
         "measure" : "",
         "owner" : "test_user",
         "owner_department" : "data owner dept",
         "destination" : "Business personnel describe the purpose of setting the business metric.",
         "guid" : null,
         "definition" : "For example, calculate the average value of a field in a database table by month.",
         "expression" : "avg(table.column)",
         "remark" : "What should I pay attention to?",
         "approval_info" : null,
         "new_biz" : null,
         "create_time" : "2024-04-20T14:27:53+08:00",
         "update_time" : "2024-04-20T14:31:44+08:00",
         "l1" : "aaa001",
         "l2" : null,
         "l3" : null,
         "biz_metric" : null,
         "summary_status" : null,
         "self_defined_fields" : [ ]
       }
     }
   }

**Status code: 400**

BadRequest

.. code-block::

   {
     "error_code" : "DS.60xx",
     "error_msg" : "The user request is illegal."
   }

**Status code: 401**

Unauthorized

.. code-block::

   {
     "error_code" : "DS.60xx",
     "error_msg" : "User authentication failed."
   }

**Status code: 403**

Forbidden

.. code-block::

   {
     "error_code" : "DS.60xx",
     "error_msg" : "The user does not have permission to call this API."
   }

Status Codes
------------

+-------------+-----------------------------------------------------------------------------+
| Status Code | Description                                                                 |
+=============+=============================================================================+
| 200         | This operation is successful, and the returned data is BizMetricVO details. |
+-------------+-----------------------------------------------------------------------------+
| 400         | BadRequest                                                                  |
+-------------+-----------------------------------------------------------------------------+
| 401         | Unauthorized                                                                |
+-------------+-----------------------------------------------------------------------------+
| 403         | Forbidden                                                                   |
+-------------+-----------------------------------------------------------------------------+
