<p>The API was created to allow DevOps and DORC Project Owners the ability to change Project related static data, namely: Project Name, URL, TFS Project, TFS Build Regex, Component Hierarchy, Component Names and Component Script Paths. The API has security, and any changes to the static data via the API will be audited in the DORC database.</p>

<h1>Find your ProjectID</h1>
<p><a href="https://YourDorcPortal/projects">https://YourDorcPortal/projects</a></p>

![image](https://github.com/user-attachments/assets/9b73b18b-ae46-41d7-ba12-eeb3db02b792)
![image](https://github.com/user-attachments/assets/cecaf5f3-6493-417d-996a-0f0c5e15bebc)

<h1>Reading a Project**(GET)</h1>
<p>To retrieve the JSON for a particular DORC project, initiate a 'GET' at the following API endpoint:</p>
<table data-macro-name="panel" data-macro-id="2fe047d0-51b8-43f7-8601-3f54e0e9e996" data-macro-schema-version="1" data-macro-body-type="RICH_TEXT">
<tbody>
<tr>
<td>
<p><a href="https://YourDorcPortal:8443/RefDataProjects/29">https://YourDorcPortal:8443/RefDataProjects/</a><strong>&lt;projectId&gt;</strong></p>
</td>
</tr>
</tbody>
</table>
<h1>Updating an existing Project (PUT)</h1>
<p>To update an existing DORC project's static data, put the JSON in the body of a HTTP message and initiate a 'PUT' at the following API endpoint:</p>
<table data-macro-name="panel" data-macro-id="cbd2b2f7-be92-4ad5-afa2-55edab5eb622" data-macro-schema-version="1" data-macro-body-type="RICH_TEXT">
<tbody>
<tr>
<td>
<p><strong><a href="https://YourDorcPortal:8443/RefDataProjects/29">https://YourDorcPortal:8443/RefDataProjects/</a></strong></p>
<p><strong>Note 1:*Make sure that when modifying the json message, you make sure to escape double-quotes with a backslash. In some cases the API will return an access-denied of other error code which not be obvious to diagnose. *Note 2:</strong> It is important to ensure that in the header of the PUT you set the 'Content-Type' value to application/json. Fiddler 4 for example uses application/octet as its default.</p>
</td>
</tr>
</tbody>
</table>
<h1>Creating a new Project (POST)</h1>
<p>To create a new DORC project, put the JSON in the body of a HTTP message and initiate a 'POST' at the following API endpoint:</p>
<table data-macro-name="panel" data-macro-id="2687dccb-248c-42a1-a58e-e0f08106a32f" data-macro-schema-version="1" data-macro-body-type="RICH_TEXT">
<tbody>
<tr>
<td>
<p><a href="https://YourDorcPortal:8443/RefDataProjects/29">https://YourDorcPortal:8443/RefDataProjects/</a></p>
</td>
</tr>
</tbody>
</table>
<h1>The JSON Structure</h1>
<p>The API is driven by JSON, and each project is represented by a single JSON. The JSON has two distinct sections: 'Project' and 'Components'.</p>
<p>The 'Project' section holds details of the Project Name, URL, TFS Project and TFS Build Regex.</p>
<p>The 'Components' section holds details of the Component Name, Script Path, whether it is a non-prod only component as well as the component Hierarchy.</p>
<p>Please see below for an example JSON:</p>
<table data-macro-name="code" data-macro-id="aec0e500-604f-49e8-9160-396847d817cb" data-macro-parameters="theme=Emacs" data-macro-schema-version="1" data-macro-body-type="PLAIN_TEXT">
<tbody>
<tr>
<td>
<pre>{
"Project": {
"ProjectId": 29,
"ProjectName": "DevOps",
"Url": "https://dev.azure.com/YourAzureDevopsOrganisation",
"TfsProject": "Fota",
"TfsBuildRegex": "^BuildPipelineName.main|^Build.Pipeline.Name1"
},
"Components": [
{
"Children": [
{
"Children": [],
"ComponentId": 419,
"ComponentName": "010 - Restore Database",
"ScriptPath"</pre>
</td>
</tr>
</tbody>
</table>
<h1>Modifying the JSON</h1>
<p><strong>Amending an existing Project (PUT):</strong></p>
<ul>
<li>Project Data: You can manipulate all Project Properties except ProjectId</li>
<li>Component Data: You can manipulate all Component Properties for existing component nodes except the ComponentIds themselves.<u><strong> If you want to add a new component node the ComponentId for the new component must be 0</strong></u>. If you want to remove a Component you must remove the component's node from the JSON. If you want to move a Component to a different Parent you must move that Component's node to the "Children" array of the Parent Component node.<br />**Note:*Make sure that you escape double quotes in the PUT message with a backslash.</li>
</ul>
<p><strong>Creating a New Project (POST):</strong></p>
<ul>
<li>Project Data: You can fill all Project Properties but ProjectId must start with 0.</li>
<li>Component Data: You can fill all Component Properties but ComponentIds must start with 0.</li>
</ul>
<h1>Auditing</h1>
<p>All Updates to an existing project (PUT) and creations of new projects (POST) are stored in the DORC database table "dbo.RefDataAudit"</p>
<h1>API Security</h1>
<p><strong>Reading a Project (GET):</strong> All Users have access</p>
<p><strong>Amending an existing Project (PUT):</strong> All AD users/groups in the Azman 'Admin' group or any AD User/Group that has an access level of '3' to a particular DORC project</p>
<p><strong>Creating a new Project (POST):</strong> All AD users/groups in the Azman 'Admin' group</p>
<h1>Postman Set up</h1>
<p>When using Postman please setup the authentication as below</p>

![image](https://github.com/user-attachments/assets/620f532d-b6da-4ec0-b727-ce880c1b1ba4)
