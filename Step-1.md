Your team lead has asked you to create an Azure App Service for your organization.

Log into your Azure portal using the Email and password provided for you to the right of these tasks.

Click the Create a resource button (look for a large plus sign), then in the Search services and marketplace field, enter Web App and hit enter. Find the result for Web App and click Create > Web App.

Fill in the following sections of the Basics tab:

Under Project Details:

Select your Azure Subscription. Your default one will be pre-populated.

Select the pre-created Resource Group.

Under Instance Details:

Enter a Name for your Web App. This name must be unique within Azure. If you see The app name is not available, add more random digits or letters to the end of the name and try again.

Leave Publish set to Code.

Set Runtime stack to ASP.NET V4.8.

The Operating System will automatically be locked to Windows.

Set your Region to Central US (if needed)

Under App Service Plan:

Leave Windows Plan as is.

Change Sku and size to Standard S1 (In the Spec Picker, it will just be listed as S1) by clicking Change size.

Note: You may have to expand See additional options to find the S1 size. 

For a production workload the Standard S1 plan is the recommended default choice. It includes features like autoscaling which will be required in one of the following challenges.

Click the Apply button.

Once done, click the blue Review + create button at the bottom of the page.

In the Review + create tab, verify that all values are correct. Once done, click the blue Create button at the bottom of the page.

Your deployment is now in progress and within a few moments Azure will have deployed the new resources. Click the blue Go to resource button.