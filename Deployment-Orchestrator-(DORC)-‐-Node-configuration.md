<p>Set up the Properties as below, changing user accounts and passwords as appropriate</p>
<p>Base build needs executing from DOrc production</p>
<p>All servers need deployment svc accounts in</p>

![image](https://github.com/user-attachments/assets/7ad20c00-321e-48f2-a3bf-0a36c98aeb44)
<p>The following list is the total current list of supported modules in the Deployment Orchestrator:</p>
<table><colgroup><col/><col/><col/></colgroup>
<tbody>
<tr>
<th>Name</th>
<th>Description</th>
<th>Win2019 Servers</th>
</tr>
<tr>
<td>Proget Repo</td>
<td>
<div>
<p>Copy nuget provider from existing VM's location: <strong>C:\Program Files\PackageManagement\ProviderAssemblies\nuget </strong></p>
<p>Register repo</p>
<pre>Register-PSRepository -Name "PowerShellModules" -SourceLocation "LINK TO PROGET" -InstallationPolicy Trusted</pre>
</div>
</td>
</tr>
<tr>
<td>local admins</td>
<td>
<div>
<table>
<tbody>
<tr>
<td>
<pre>$entities = @("Insert your service accounts here")
$LocalAdminsGroup = "Administrators"
foreach ($entity in $entities) {
 try {
 Add-LocalGroupMember -Group "Administrators" -Member $entity
 } catch {
 Write-Host "Failed to add $Group to $LocalAdminsGroup. Error: $_"
 }
}</pre>
</td>
</tr>
</tbody>
</table>
</div>
</td>
</tr>
<tr>
<td>Local Security Policies</td>
<td>
<div>
<p>added the account under which the service is running to the following policies:</p>
<ul>
<li>Logon as service</li>
<li>Replace a process level token</li>
</ul>
<p>reboot the server</p>
</div>
</td>
</tr>
<tr>
<td>Visual Studio 2019</td>
<td>
<div>
<p>Install Visual Studio with attached configuration</p>
</div>
</td>
</tr>
<tr>
<td>.NET Runtime</td>
<td>
<div>
<p>\\Trading Devops Fileshare\TFS_Packages\NetRuntime\</p>
</div>
</td>
</tr>
<tr>
<td>Deployment Module</td>
<td>This is the core deployment module that performs all the basic functionality. ie. MSI's, dacpac's etc</td>
<td>
<p>Link to Published Dorc Module (latest)</p>
<p><strong>INSTALLED ON DEMAND</strong></p>
</td>
</tr>
<tr>
<td>Endur Module</td>
<td>This module provides the core functionality for deploying Endur and deploying packages into Endur</td>
<td>
<p>Link to Published ENDUR Module(latest)</p>
<p><strong>INSTALLED ON DEMAND</strong></p>
</td>
</tr>
<tr>
<td>SQL PowerShell Tools</td>
<td>
<pre>SQL server module link </pre>
<p><strong>INSTALLED ON DEMAND</strong></p>
</td>
</tr>
<tr>
<td>SSIS Module</td>
<td>
<p>SQL Server 2019 Standard (Client Tools SDK &amp; Tools only)</p>
<div>
<p><strong>en_sql_server_2019_standard_x64_dvd_814b57aa.iso</strong></p>
</div>

![image](https://github.com/user-attachments/assets/b18af45d-c6a7-4b92-a09b-33ae00bc3220)
</td>
</tr>
<tr>
<td>SSAS Module</td>
<td>
<p>Install <strong>SSMS 20</strong> for "C:\Program Files (x86)\Microsoft SQL Server Management Studio 20\Common7\IDE\Microsoft.AnalysisServices.Deployment.exe"<br/>Install <strong>SSMS 18</strong> for "C:\Program Files (x86)\Microsoft SQL Server Management Studio 18\Common7\IDE\Microsoft.AnalysisServices.Deployment.exe"<br/>Install <strong>SSMS 16</strong> for "C:\Program Files (x86)\Microsoft SQL Server\130\Tools\Binn\ManagementStudio\Microsoft.AnalysisServices.Deployment.exe"</p>
</td>
</tr>
<tr>
<td>SSRS Module</td>
<td>
<div>
<p>https://www.prajwaldesai.com/system-administrator-has-set-policies-to-prevent-installation/</p>
<table>
<tbody>
<tr>
<td>
<p>On the Turn off Windows Installer setting box, click Enabled. Under <strong>Options</strong> &gt; <strong>Disable Windows Installer</strong> &ndash; Click the drop-down and select <strong>Never</strong>.</p>
<p>In the group policy editor, expand <strong>Windows Settings</strong> &gt; <strong>Security Settings</strong> &gt; <strong>Software Restriction Policies</strong>. Right click Software Restriction Policies and click <strong>New Software Restriction Policies</strong>.</p>
</td>
</tr>
</tbody>
</table>
</div>
</td>
</tr>
<tr>
<td>Microsoft HPC Pack 2012 R2 Client Components</td>
<td>
<p>This is the client tools for Microsoft HPC that allow Deployment Orchestrator to automat the release of the Grid Platform.</p>
<p><strong>Note:</strong> Post install, the PATH environment variable is updated to move the newly added path to the end.</p>
</td>
<td>
<div>
<p>https://www.microsoft.com/en-us/download/details.aspx?id=49922</p>
<p>download - HPC2012R2_Update3_Full_Refresh_4.5.5202.zip</p>

![image](https://github.com/user-attachments/assets/a2f006f4-28df-4d66-8f48-131830d36806)
<p>alternately install 2019 Download HPC Pack 2019 Update 2 from Official Microsoft Download Center</p>
</div>
</td>
</tr>
<tr>
<td>Microsoft Service Fabric SDK</td>
<td>
<div>
<p>https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-get-started</p>
<ol>
<li>Install <strong>MicrosoftServiceFabric </strong>first</li>
</ol>
<table>
<tbody>
<tr>
<td>
<pre>Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
.\MicrosoftServiceFabric.10.1.2493.9590.exe /accepteula </pre>
</td>
</tr>
</tbody>
</table>
<p>2. install "<strong>MicrosoftServiceFabricSDK.7.1.2493.msi</strong>" afterwards</p>
</div>
</td>
</tr>
<tr>
<td>Microsoft Endpoint Configuration Manager</td>
<td>SCCM</td>
<td>
<div>
<p>Install "SCCM AdminConsole.msi"</p>
<p>connect to <strong>your SCCM server </strong></p>
<p>when prompted with outdated version, click <strong>"cancel" </strong></p>
<p></p>
<p>Open the 'Configuration Manager Console' after install to also install any updates in any account that will use it nonprod+prod</p>
</div>
</td>
</tr>
<tr>
<td>Active Batch V12</td>
<td>
<div>
<p>Active Batch V12.7 install</p>
</div>
</td>
</tr>
<tr>
<td>snap restore</td>
<td>
<p>How to prepare server for running snap restore scripts</p>
</td>
<td>
<pre>Install-Module -Name "PureSSSToolkit" -RequiredVersion "24.8.29.1" -Repository "PowerShellModules"<br/>Install-Module -Name "PureStoragePowerShellToolkit" -RequiredVersion "1911.0" -Repository "PowerShellModules"<br/>Install-Module -Name "PureStoragePowerShellSDK" -Requiredversion "1.16.6.0" -Repository "PowerShellModules"<br/>Install-Module -Name "dbatools" -RequiredVersion "2.1.30" -Repository "PowerShellModules"<br/>Install-Module -Name "Logging" -RequiredVersion "4.8.5" -Repository "PowerShellModules"</pre>
</td>
</tr>
<tr>
<td>openlink</td>
<td>openlink binaries</td>
<td>
<p>if your company use ENDUR, please install ENDUR fat client</p>
</td>
</tr>
<tr>
<td>init-env</td>
<td>copy "C:\Windows\System32\WindowsPowerShell\v1.0\Init-Env.ps1" from the existing DORC Node</td>
</tr>
<tr>
<td>MongoDB Database Tools</td>
<td>
<p>https://www.mongodb.com/try/download/database-tools</p>
</td>
</tr>
<tr>
<td>.net 4.8</td>
<td>
<p>https://dotnet.microsoft.com/download/dotnet-framework/thank-you/net48-web-installer</p>
<p>Install .net 4.8 and reboot servers</p>
<p>"NDP481-x86-x64-AllOS-ENU.exe"</p>
</td>
</tr>
<tr>
<td>UrlRewrite</td>
<td>
<p>https://www.iis.net/downloads/microsoft/url-rewrite</p>
<p>"rewrite_amd64_en-US.msi"</p>
</td>
</tr>
<tr>
<td>SQLPackage</td>
<td>Version 160 or newer is required for deploying DACPAC files to Azure SQL Servers. (currently installed version: 162.5.57.1)</td>
<td>DacFramework_v_162_5_57_1.msi</td>
</tr>
<tr>
<td>AspNetCoreModuleV2</td>
<td>https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-aspnetcore-9.0.4-windows-hosting-bundle-installer</td>
</tr>
</tbody>
</table>
<h1>Additional Configuration</h1>
<p>Following policy should be configured on the DORC nodes in order to CredSSP related functionality to be working:</p>
<ol>
<li>Use gpedit.msc and configured at the following policies: Computer Configuration -&gt; Administrative Templates -&gt; System -&gt; Credentials Delegation
<ol>
<li>Allow delegating Fresh Credentials
<ol>
<li>add <strong><em>wsman/*</em></strong> and <em><strong>wsman/*.</strong></em> to the list</li>
</ol>
</li>
<li>Allow delegating Fresh Credentials with NTLM-only Server Authentication
<ol>
<li>add <em><strong>wsman/*.[YOUR DOMAIN] </strong></em>to the list of the servers</li>
</ol>
</li>
</ol>
</li>
</ol>