
<h1>Adding Property Values</h1>
<p>1) Go to the Deployment Orchestrator website, open Environments page <a href="http://yourDORCportal/environments">http://yourDORCportal/environments</a> and select environment to add the property to. Open 'Variables' tab </p>

![image](https://github.com/user-attachments/assets/da757987-69ae-4201-8d66-5dde93516f42)
<table style="background-image: url('https://wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e3BhbmVsfQ&amp;locale=en_GB&amp;version=2'); background-repeat: no-repeat;" data-macro-name="panel" data-macro-id="2d285834-57c5-40ba-ba06-261246330913" data-macro-schema-version="1" data-macro-body-type="RICH_TEXT">
<tbody>
<tr>
<td>
<p>2) Type the name of the property you would like to add to your environment in 'Existing Variable Name' fiend, enter value to 'Value' field followed by clicking 'Add Variable Value' button. </p>

![image](https://github.com/user-attachments/assets/5dbacea4-8dc3-455c-805b-693bd6b42122)

</td>
</tr>
</tbody>
</table>
<h1>Adding Database Property Values</h1>
<p><strong>Property Values should never have explicitly defined database names/instances We never hard code database names / instance names in property values. </strong></p>
<p><strong>This is because database information is managed in a central Environment Management Database by Development Support. </strong></p>
<p><strong>Do not hardcode and let database properties get out of sync over time. Instead please follow the below instructions for Adding database property Values</strong></p>
<table style="background-image: url('https://wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e3BhbmVsfQ&amp;locale=en_GB&amp;version=2'); background-repeat: no-repeat;" data-macro-name="panel" data-macro-id="e665a60f-6a99-4106-8cab-a56f2e84b53c" data-macro-schema-version="1" data-macro-body-type="RICH_TEXT">
<tbody>
<tr>
<td>
<p>Database information for an environment is stored on the environment management website (<a href="http://yourDORCportal/databases">http://yourDORCportal/databases</a>) and we just have to reference this entry in the property value.</p>
</td>
</tr>
</tbody>
</table>
<p>1) Go to the Deployment Orchestrator website website and find the environment whose database details you would like to view. Open 'Databases' tab </p>
<table style="background-image: url('https://wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e3BhbmVsfQ&amp;locale=en_GB&amp;version=2'); background-repeat: no-repeat;" data-macro-name="panel" data-macro-id="16332243-99c2-4a6b-a28d-a53d769766c5" data-macro-schema-version="1" data-macro-body-type="RICH_TEXT">

![image](https://github.com/user-attachments/assets/55f9e6f0-4c9d-45dc-bb41-d73ac2f716d1)


<p>2) Take note of the Database &lsquo;Type&rsquo; of interest - in case of this example it would be <strong>"AppDB"</strong> </p>
</table>
<p>3) To select the database name, the property value in deployment orchestrator would be &lsquo;$DbName_Type$.</p>
<p></p>
<p>To select the database instance, the property value in deployment orchestrator would be &lsquo;$DbServer_Type$ Using the above screenshot as the example database:</p>

![image](https://github.com/user-attachments/assets/3903462c-ffaf-464a-aa91-0eb2b6decb3f)
<p></p>
<table style="background-image: url('https://wiki/plugins/servlet/confluence/placeholder/macro-heading?definition=e3BhbmVsfQ&amp;locale=en_GB&amp;version=2'); background-repeat: no-repeat;" data-macro-name="panel" data-macro-id="7c0481b5-973d-40a2-a1f6-56d5678d8a69" data-macro-schema-version="1" data-macro-body-type="RICH_TEXT">
<tbody>
<tr>
<td>
<p>Please note if the database type has spaces in the name the space is <strong> replaced with underscores </strong> in the property value:</p>
<p></p>
<p>More info about the environmental variables can be found here: <strong><a href="/display/IT/Environmental+DOrc+Properties" data-linked-resource-id="32858074" data-linked-resource-version="5" data-linked-resource-type="page" data-linked-resource-default-alias="Environmental DOrc Properties" data-base-url="https://wiki">Environmental DOrc Properties</a></strong></p>
</td>
</tr>
</tbody>
</table>
<h1>Updating Property Values</h1>
<p>1) Go to the environment's 'Variables' tab</p>
<p></p>

![image](https://github.com/user-attachments/assets/9f83f80d-81d0-408a-ae13-2b3a4e7a422c)

<p>2) Search for the property using the 'Variable Name' search box or the column filters </p>

![image](https://github.com/user-attachments/assets/b3787f74-2c04-4018-976c-fe364e4a8976)

<p>3) Click on the pencil to edit the property value. Update the value and then click 'Save' to register the update</p>

![image](https://github.com/user-attachments/assets/784cd1bc-4af0-453b-a2bd-9ea2fbec11c5)

<p></p>
<h1>Deleting Property Values</h1>
<p>1) Go to the environment's 'Variables' tab</p>

![image](https://github.com/user-attachments/assets/9f83f80d-81d0-408a-ae13-2b3a4e7a422c)
<p></p>
<p>2) Search for the property using the 'Variable Name' search box or the column filters </p>

![image](https://github.com/user-attachments/assets/b3787f74-2c04-4018-976c-fe364e4a8976)
<p>3) Click on the &lsquo;cross&rsquo; button to delete the property value.</p>

![image](https://github.com/user-attachments/assets/52e0e30a-cf8d-4e93-abc8-dd6204d91184)

<p></p>
