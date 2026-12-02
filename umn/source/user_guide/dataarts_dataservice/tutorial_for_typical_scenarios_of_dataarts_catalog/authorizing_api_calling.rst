:original_name: dataartsstudio_01_7711.html

.. _dataartsstudio_01_7711:

Authorizing API Calling
=======================

An API that uses app or IAM authentication can be called only after it is authorized.

You can select an authorization method for an API based on the authentication mode configured during API creation. APIs that use app authentication can be authorized using an app. For details, see :ref:`Authorizing an API Which Uses App Authentication to Apps <dataartsstudio_01_0333>`. APIs that use IAM authentication can be authorized using an app or whitelist. For details about authorization using an IAM app, see :ref:`Authorizing an API Which Uses IAM Authentication to Apps <dataartsstudio_01_0337>`. For details about authorization using a whitelist, see :ref:`Authorizing an API Which Uses IAM Authentication Through a Whitelist <dataartsstudio_01_0338>`. If non-API developers want to call APIs, they can contact API developers for authorization or apply for API authorization by themselves. For details about how to apply for API authorization, see :ref:`Applying for API Authorization <dataartsstudio_01_0334>`.

This section describes how to authorize an API that uses app authentication to an app.

Creating an App
---------------

#. On the DataArts Studio console, locate a workspace and click **DataArts DataService**.

#. In the left navigation pane, choose an edition, for example, **Exclusive Edition**. The **Overview** page is displayed.

#. Choose **API Calling** > **Apps**.

#. On the displayed page, click **Create**. In the displayed **Create App** dialog box, enter an app name and select an app type.

   -  **IAM**: APIs using IAM authentication can be authorized to apps of this type. The name of an app of the IAM type is fixed at the a cloud platform account. Only one such app can be created for each DataArts Studio instance and is visible to all workspaces in the instance.
   -  **APP**: APIs using app authentication can be authorized to apps of this type. You can authorize APIs using different app authentication modes to different apps to improve data security.

   Select **APP**. APIs using the APP authentication mode can be authorized only to apps of the APP type.


   .. figure:: /_static/images/en-us_image_0000002586557097.png
      :alt: **Figure 1** Creating an app

      **Figure 1** Creating an app

#. Click **OK**.

#. After the app is created, its name and ID are displayed in the app list.


Authorizing API Calling
-----------------------

#. On the DataArts Studio console, locate a workspace and click **DataArts DataService**.

#. In the left navigation pane, choose an edition, for example, **Exclusive** to enter the **Overview** page.

#. Choose **API Development** > **APIs**.

#. Click **More** in the **Operation** column of the created API and select **View Authorization**. On the **Complete Information** tab page, click **Assign Authorization**.

#. On the **Authorize Apps** page, set **Expires**, select a cluster, and select one or more apps. Click **OK**.

   In this example, select the app you created.


   .. figure:: /_static/images/en-us_image_0000002555877168.png
      :alt: **Figure 2** Authorize Apps

      **Figure 2** Authorize Apps

#. After the application is approved by the review center, the API authorization is successful.

   -  If you are a developer, contact the reviewer to review your request. After your request is approved, the API authorization is successful.
   -  If you are both a developer and a reviewer, skip this step.
   -  If you are a reviewer rather than a developer, go to the **Review Center** page to review the request.
