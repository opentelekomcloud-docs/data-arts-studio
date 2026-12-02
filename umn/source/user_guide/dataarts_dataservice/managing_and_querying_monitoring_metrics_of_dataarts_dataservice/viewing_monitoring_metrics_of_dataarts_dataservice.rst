:original_name: dataartsstudio_01_7692.html

.. _dataartsstudio_01_7692:

Viewing Monitoring Metrics of DataArts DataService
==================================================

Scenario
--------

You can use Cloud Eye to monitor the running status of exclusive clusters. You can obtain the monitoring metrics on the Cloud Eye management console.

Monitored data takes some time for transmission and display. The status displayed on the Cloud Eye console is the status obtained 5 to 10 minutes before. You can view the monitored data of an exclusive cluster 5 to 10 minutes after it is created.

Prerequisites
-------------

-  The exclusive cluster is running properly.

   If a cluster fails to be restarted or is unavailable, its monitoring metrics are unavailable. You can view the monitored data only after the cluster is restarted or recovered.

-  The exclusive cluster has been properly running for about 10 minutes.

   The monitored data and graphs are available for a cluster after the cluster runs for some time.

-  :ref:`Cloud Eye monitoring <dataartsstudio_01_0314__li783016172491>` has been enabled for the cluster.

Procedure
---------

#. Access the DataArts DataService Exclusive console and choose **Clusters**. Locate a cluster, click **More** in the **Operation** column, and select **View Metric** from the drop-down list.

#. On the displayed page, view the graphs of all monitoring metrics.


   .. figure:: /_static/images/en-us_image_0000002555717816.png
      :alt: **Figure 1** Viewing metrics

      **Figure 1** Viewing metrics


   .. figure:: /_static/images/en-us_image_0000002586557369.png
      :alt: **Figure 2** Viewing Monitoring Metrics

      **Figure 2** Viewing Monitoring Metrics

#. Click |image1| in the upper right corner of a graph to enlarge the graph.

#. Select a period in the upper left corner to view the metric changes in that period.

.. |image1| image:: /_static/images/en-us_image_0000002586557367.png
