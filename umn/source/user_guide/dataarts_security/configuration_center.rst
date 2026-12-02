:original_name: dataartsstudio_01_1186.html

.. _dataartsstudio_01_1186:

Configuration Center
====================

In the configuration center, you can configure the policy for deleting permission review service tickets.

Notes and Constraints
---------------------

-  Only the DARTS Administrator, Tenant Administrator, and data security administrator can configure parameters in the configuration center.
-  You can set the number of days before service tickets are dumped to 30, 60, 90, 120, 150, or 180, set the number of days before service tickets are deleted to 7, 15, or 30, and set the maximum number of service tickets that can be dumped to 10,000, 20,000, ..., or 100,000.

Configuring the Permission Review Service Ticket Deletion Policy
----------------------------------------------------------------

#. On the DataArts Studio console, locate a workspace and click **DataArts Security**.

#. In the navigation pane on the left, choose **Configuration Center**.

   On the displayed **Permission Review Service Ticket Deletion Policy** page, set the parameters listed in :ref:`Table 1 <dataartsstudio_01_1186__table43125292818>`.

   .. _dataartsstudio_01_1186__table43125292818:

   .. table:: **Table 1** Parameters on the Permission Review Service Ticket Deletion Policy page

      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Parameter                         | Description                                                                                                                                                                                                                                                                                              |
      +===================================+==========================================================================================================================================================================================================================================================================================================+
      | Dump Service Ticket               | Whether to enable or disable the dump of service tickets.                                                                                                                                                                                                                                                |
      |                                   |                                                                                                                                                                                                                                                                                                          |
      |                                   | -  If you enable this function, service tickets in **Pending dump** state will be dumped to the specified OBS path in the early morning of the next day. The dumped service tickets will be in Dumped state, and those that fail to be dumped will be retried in the early morning of the following day. |
      |                                   |                                                                                                                                                                                                                                                                                                          |
      |                                   |    Starting from the time when the status of a service ticket becomes **Dumped**, the service ticket will be deleted after the specified **Days Before Deletion**.                                                                                                                                       |
      |                                   |                                                                                                                                                                                                                                                                                                          |
      |                                   | -  If you disable this function, service tickets will not be dumped.                                                                                                                                                                                                                                     |
      |                                   |                                                                                                                                                                                                                                                                                                          |
      |                                   |    If the configured days have passed after the statuses of service tickets change to **Pending dump**, the service tickets will be deleted.                                                                                                                                                             |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | OBS Path                          | OBS bucket and path to which service tickets will be dumped. If no OBS path is configured, service ticket dumping is disabled.                                                                                                                                                                           |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Days Before Dump                  | If approved, rejected, or withdrawn service tickets are stored for more than the configured days, the statuses of these service tickets will become Pending dump.                                                                                                                                        |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Max. Service Tickets              | Maximum number of approved, rejected, and withdrawn service tickets. The statuses of excess service tickets will be Pending, and the service tickets will be displayed in time sequence.                                                                                                                 |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
      | Days Before Deletion              | If the configured days have passed after the statuses of service tickets change to **Pending dump** or **Dumped**, the service tickets will be deleted.                                                                                                                                                  |
      +-----------------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+


   .. figure:: /_static/images/en-us_image_0000002586397151.png
      :alt: **Figure 1** Configuration Center page

      **Figure 1** Configuration Center page
