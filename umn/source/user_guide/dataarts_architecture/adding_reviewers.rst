:original_name: dataartsstudio_01_0623.html

.. _dataartsstudio_01_0623:

Adding Reviewers
================

In the DataArts Architecture module, all business processes must be approved. Therefore, add reviewers first before conducting any operations.

A reviewer must be a member who has the review permissions in the current workspace. Only users with the workspace administrator role or the DARTS Administrator system role or **Tenant Administrator** has the permission to add reviewers.

.. _dataartsstudio_01_0623__en-us_topic_0190201557_section128061611164613:

Adding a Reviewer
-----------------

A reviewer must be a member who has the review permissions in the current workspace. You can edit and add workspace members in **Workspaces** on the DataArts Studio homepage.

#. Log in to the DataArts Studio console by following the instructions in :ref:`Accessing the DataArts Studio Instance Console <dataartsstudio_01_0001>`.

#. On the DataArts Studio console, locate a workspace and click **DataArts Architecture**.

#. In the navigation pane, choose **Configuration Center**. On the displayed page, click **Reviewers**.

#. On the **Reviewer Management** tab page, click **Add**.

#. Select a reviewer, enter their mobile number and email address, and click **OK**.

   Reviewers must be members who have review permissions in the current workspace. Only the administrator, developers, and users who have the permission to process applications in the review center have review permissions.

   .. note::

      -  You can only select reviewers from the given list. To enable a user to be available in the given list, add the user as a workspace member in **Workspaces** on the DataArts Studio homepage.
      -  If you select **SMS** or **Email** for **Notification Type**, DataArts Studio automatically creates a topic in SMN after the reviewer is added.

         -  The topic name is in the following format: DataArts_Subject_Reviewer\_\ **Project** **name**\ \_\ **Project** **ID**-dlg_ds\_\ **Reviewer name**.


   .. figure:: /_static/images/en-us_image_0000002586398659.png
      :alt: **Figure 1** Adding a reviewer

      **Figure 1** Adding a reviewer

   .. note::

      You can add multiple reviewers if needed.

Related Operations
------------------

On the DataArts Architecture page, choose **Configuration Center** in the left navigation pane. On the displayed page, click the **Reviewers** tab to manage reviewers.


.. figure:: /_static/images/en-us_image_0000002586558615.png
   :alt: **Figure 2** Reviewer Management page

   **Figure 2** Reviewer Management page

-  **Searching for a reviewer**

   In the upper right corner of the reviewer list, enter the name of the reviewer you are looking for and click |image1|.

-  **Deleting a reviewer**

   In the reviewer list, select the reviewer you want to delete, and click **Delete**.

Adding SMN Subscriptions
------------------------

This function allows the notifications of publishing review requests in DataArts Architecture to be reported to your management system. You can view the IDs and content of the received notifications, and call the review management APIs of DataArts Architecture to review the requests.

.. note::

   The SMN subscription function is disabled by default. Enable this function and **add an SMN subscription** if you want to allow the notifications of publishing review requests in DataArts Architecture to be reported to your management system.

**Constraints:**

#. In the self-service review scenario, no notification is sent to your system.
#. DataArts Architecture is not interconnected with your system. Instead, it sends notifications to your system through SMN over HTTPS.
#. SMN HTTPS must be supported.

**To add an SMN subscription, perform the following steps:**

#. In the navigation pane, choose **Configuration Center**. On the displayed page, click the **Reviewers** tab.
#. Click **Add SMN Subscription**.
#. In the displayed dialog box, set **SMN Topic** and **Associated Reviewers**. You can select multiple reviewers.
#. Click **Confirm** to add the SMN subscription. The added SMN subscription is displayed in the SMN subscription list.

   .. note::

      SMN topic subscription is enabled by default. If you do not want notifications to be sent to your system, you can disable this function.

**More operations on SMN subscriptions**

-  Click **Edit** to modify the associated reviewers of an SMN subscription.
-  Click **Delete** to delete SMN subscriptions. You can delete multiple SMN subscriptions at a time.
-  You can query SMN subscriptions by keyword.

.. |image1| image:: /_static/images/en-us_image_0000002555878684.png
