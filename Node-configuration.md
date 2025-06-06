<p>The following list is the total current list of supported modules in the Deployment Orchestrator:</p>
<table><colgroup><col/><col/></colgroup>
<tbody>
<tr>
<th>Component Name</th>
<th>
<p>Installation</p>
<p>step</p>
</th>
</tr>
<tr>
<td>Proget Repo</td>
<td>
<ol>
<li>Install Microsoft.PackageManagement.NuGetProvider</li>
<li>Register repo</li>
</ol>
<p>Register-PSRepository -Name "PowerShellModules" -SourceLocation "https://YourPackagesManagerLink:8143/nuget/PowerShellModules/" -InstallationPolicy Trusted</p>
</td>
</tr>
<tr>
<td>local admins</td>
<td>
<ol>
<li>add deployment accounts to local admins</li>
<li>provide permissions described on Run As Capability page</li>
</ol>
</td>
</tr>
<tr>
<td>Visual Studio Professional 2019</td>
<td>
<div>
<p>Install in the following configuration</p>
<table>
<tbody>
<tr>
<td>
<pre>{
 "version": "1.0",
 "components": [
 "Microsoft.VisualStudio.Component.CoreEditor",
 "Microsoft.VisualStudio.Workload.CoreEditor",
 "Microsoft.VisualStudio.Component.NuGet",
 "Microsoft.VisualStudio.Component.Roslyn.Compiler",
 "Microsoft.VisualStudio.Component.Roslyn.LanguageServices",
 "Microsoft.Net.Component.4.8.SDK",
 "Microsoft.Net.Component.4.7.2.TargetingPack",
 "Microsoft.Net.ComponentGroup.DevelopmentPrerequisites",
 "Microsoft.Component.MSBuild",
 "Microsoft.VisualStudio.Component.TextTemplating",
 "Microsoft.VisualStudio.Component.SQL.ADAL",
 "Microsoft.VisualStudio.Component.SQL.LocalDB.Runtime",
 "Microsoft.VisualStudio.Component.Common.Azure.Tools",
 "Microsoft.VisualStudio.Component.SQL.CLR",
 "Microsoft.VisualStudio.Component.MSODBC.SQL",
 "Microsoft.VisualStudio.Component.MSSQL.CMDLnUtils",
 "Microsoft.VisualStudio.Component.ManagedDesktop.Core",
 "Microsoft.Net.Component.4.5.2.TargetingPack",
 "Microsoft.Net.Component.4.5.TargetingPack",
 "Microsoft.VisualStudio.Component.SQL.SSDT",
 "Microsoft.Net.Component.4.TargetingPack",
 "Microsoft.Net.Component.4.7.TargetingPack"
 ],
 "extensions": [
 "https://marketplace.visualstudio.com/items?itemName=ProBITools.MicrosoftReportProjectsforVisualStudio",
 "https://marketplace.visualstudio.com/items?itemName=ProBITools.MicrosoftAnalysisServicesModelingProjects"
 ]
}</pre>
</td>
</tr>
</tbody>
</table>
</div>
</td>
</tr>
<tr>
<td>.NET Runtime</td>
<td>Microsoft.AspNetCore.App 8.0.0<br/>Microsoft.NETCore.App 8.0.0<br/>Microsoft.NETCore.App 8.0.8<br/>Microsoft.WindowsDesktop.App 8.0.8</td>
</tr>
<tr>
<td>Deployment Module</td>
<td>https://www.powershellgallery.com/packages/DOrcDeployModule/25.4.3.1</td>
</tr>
<tr>
<td>Endur Module</td>
<td>
<p>This module provides the core functionality for deploying Endur and deploying packages into Endur</p>
<p>[Once this module is available publicly, the link will be posted here]</p>
</td>
</tr>
<tr>
<td>SQL PowerShell Tools</td>
<td>https://www.powershellgallery.com/packages/Sqlserver/22.2.0</td>
</tr>
<tr>
<td>SSIS Module</td>
<td>
<div>
<p>Install SQL Server 2019 Standard (Client Tools SDK &amp; Tools only)</p>
</div>

![image](https://github.com/user-attachments/assets/2c1caa9c-7207-442e-b1da-6ddf3871db1a)
</td>



</tr>
<tr>
<td>SSAS Module</td>
<td>
<div>
<p>Install <strong>SSMS 20</strong> for "C:\Program Files (x86)\Microsoft SQL Server Management Studio 20\Common7\IDE\Microsoft.AnalysisServices.Deployment.exe"<br/>Install <strong>SSMS 18</strong> for "C:\Program Files (x86)\Microsoft SQL Server Management Studio 18\Common7\IDE\Microsoft.AnalysisServices.Deployment.exe"<br/>Install <strong>SSMS 16</strong> for "C:\Program Files (x86)\Microsoft SQL Server\130\Tools\Binn\ManagementStudio\Microsoft.AnalysisServices.Deployment.exe"</p>
</div>
</td>
</tr>
<tr>
<td>Fix for "System administrator has set policies to prevent this installation"</td>
<td>
<p>Local Group Policy Editor</p>
<ol>
<li>Turn off <strong>Windows Installer</strong>
<ol>
<li><strong>Under Options &gt; Disable Windows Installer &ndash; Click the drop-down and select Never</strong></li>
</ol>
</li>
<li>In the group policy editor, expand <strong>Windows Settings</strong> &gt; <strong>Security Settings</strong> &gt; <strong>Software Restriction Policies</strong>.
<ol>
<li>Right click Software Restriction Policies and click <strong>New Software Restriction Policies</strong>.</li>
<li>Specify policy to apply to<strong> all users except local administrators</strong></li>
</ol>
</li>
</ol>
</td>
</tr>
<tr>
<td>Microsoft HPC Pack 2012 R2 Client Components</td>
<td>
<div>
<p>This is the client tools for Microsoft HPC that allow Deployment Orchestrator to automat the release of the Grid Platform.</p>
<p><strong>Note:</strong> Post install, the PATH environment variable is updated to move the newly added path to the end.</p>
<p>https://www.microsoft.com/en-us/download/details.aspx?id=49922</p>
<p>download - HPC2012R2_Update3_Full_Refresh_4.5.5202.zip</p>
<p>alternatevly install 2019 Download HPC Pack 2019 Update 2 from Official Microsoft Download Center</p>
</div>

![image](https://github.com/user-attachments/assets/1bf1e4ba-5197-4928-ac77-c9e8f8517308)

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
<p>2. install "\\Trading Devops Fileshare\e$\DORC_Packages\MicrosoftServiceFabricSDK.7.1.2493.msi" afterwards</p>
</div>
</td>
</tr>
<tr>
<td>Microsoft Endpoint Configuration Manager</td>
<td>
<div>
<ol>
<li>Install SCCM console</li>
<li>connect to your sccm server</li>
<li>Open the 'Configuration Manager Console' after install to also install any updates in any account that will use it nonprod+prod</li>
<li>Hit "connect via windows PowerShell" to register cmdlets</li>
</ol>
</div>

![image](https://github.com/user-attachments/assets/60d8b16f-be75-4807-88d3-d18f4788fb0f)

</td>
</tr>
<tr>
<td>Active Batch V12</td>
<td>Install Active Batch v12 console (without agent)</td>
</tr>
<tr>
<td>snap restore</td>
<td>Deployment Portal support snap restores. Please configure it according to your architecture</td>
</tr>
<tr>
<td>openlink</td>
<td>openlink binaries are required for Endur and they should be installed the same way they installed on end users' machines</td>
</tr>
<tr>
<td>init-env</td>
<td>
<div>
<p>This is outdated configuration and we plan to get rid of it in the next releases</p>
<ol>
<li>Create "init-env.ps1" file in C:\Windows\System32\WindowsPowerShell\v1.0 folder</li>
<li>Paste following content:
<table>
<tbody>
<tr>
<td>
<p>#Requires -version 5.1</p>
<p># Code added to script to fix SqlServer module issue<br/>if (($env:COMPUTERNAME.StartsWith("YOUR DORC APP SERVER NAME") -or $env:COMPUTERNAME.Contains("YOUR DORC APP SERVER NAME")) -and (-not (Get-Module -Name SqlServer)))<br/>{<br/> Write-Host "[Init-Env] Running on DOrc node..."<br/> Push-Location<br/> Import-Module SqlServer -DisableNameChecking -WarningAction SilentlyContinue -ErrorAction SilentlyContinue<br/> Pop-Location<br/>}</p>
<p># Output some debug info<br/>write-host "[Init-Env] Running on:" $env:COMPUTERNAME<br/>$user=whoami<br/>Write-Host "[Init-Env] Running as:" $user<br/>$curDir = (Get-Item -Path ".\" -Verbose).FullName<br/>write-host "[Init-Env] Folder: " $curDir</p>
<p># PowerShellGet module wrapper<br/>function global:Install-ModuleFromRepo<br/>(<br/> [Parameter(Position = 0, Mandatory = $true)] [string] $moduleName,<br/> [Parameter(Position = 1, Mandatory = $true)] [string] $version,<br/> [Parameter(Position = 2, Mandatory = $false)] [string] $repoName = "PowerShellModules",<br/> [Parameter(Position = 3, Mandatory = $false)] [string] $repoUrl = "https://YourPackageManager:8143/nuget/PowerShellModules/"<br/>)<br/>{<br/> write-host ""<br/> $result = $true<br/> if (!($version.Contains("."))) { write-host "[Install-ModuleFromRepo] version doesn't seem correct:" $version ; $result = $false }<br/> if (!($repoUrl.Contains("://"))) { write-host "[Install-ModuleFromRepo] repo url doesn't seem correct:" $repoUrl ; $result = $false }<br/> if ($result) { <br/> $installed = Get-InstalledModule -Name $moduleName -Requiredversion $version -WarningAction SilentlyContinue -ErrorAction SilentlyContinue<br/> if ($installed.Name -eq $moduleName) {<br/> write-host "[Install-ModuleFromRepo] $moduleName version $version is already installed..."<br/> } else {<br/> if ($result) {<br/> if (-not (Get-PSRepository -Name $repoName -WarningAction SilentlyContinue -ErrorAction SilentlyContinue)) {<br/> write-host "[Install-ModuleFromRepo] Registering repo: $repoName" <br/> Register-PSRepository -Name $repoName -SourceLocation $repoUrl -PublishLocation $repoUrl -InstallationPolicy Trusted <br/> Get-PSRepository<br/> if (-not (Get-PSRepository -Name $repoName -WarningAction SilentlyContinue -ErrorAction SilentlyContinue)) { write-host "[Install-ModuleFromRepo] Failed to register repo: $repoName" ; $result = $false } <br/> } else { write-host "[Install-ModuleFromRepo] $repoName repo is already registered..." }<br/> }<br/> if ($result) {<br/> $repos = Get-PSRepository<br/> foreach ($repo in $repos) { write-host "[Install-ModuleFromRepo] Resistered repo:" $repo.Name "`t" $repo.SourceLocation}<br/> $testModule = Find-module -Name $moduleName -RequiredVersion $version -WarningAction SilentlyContinue -ErrorAction SilentlyContinue<br/> if ([string]::IsNullOrEmpty($testModule)) { write-host "[Install-ModuleFromRepo] $moduleName is not available on the registered repos..." ; $result = $false } else {<br/> write-host "[Install-ModuleFromRepo]" $testModule.Name "has been found on" $testModule.Repository "attempting pull..."<br/> Install-Module -Name $testModule.Name -Requiredversion $version -AllowClobber -WarningAction SilentlyContinue -ErrorAction SilentlyContinue<br/> $installedCheck = Get-InstalledModule -Name $moduleName -Requiredversion $version -WarningAction SilentlyContinue -ErrorAction SilentlyContinue<br/> if ($installedCheck.Name -eq $moduleName) {<br/> write-host "[Install-ModuleFromRepo] Success..."<br/> } else { write-host "[Install-ModuleFromRepo] Failed..." ; $result = $false }<br/> }<br/> }<br/> }<br/> }<br/> if ($result) {<br/> $installed = Get-InstalledModule -Name $moduleName -Requiredversion $version -WarningAction SilentlyContinue -ErrorAction SilentlyContinue<br/> $moduleToImport = $installed.InstalledLocation + "\" + $installed.Name + ".psm1"<br/> write-host "[Install-ModuleFromRepo] Importing:" $moduleToImport<br/> Import-Module -Global -Name $moduleToImport -Force -WarningAction SilentlyContinue -ErrorAction SilentlyContinue<br/> $lastCheck = Get-Module -Name $moduleName -WarningAction SilentlyContinue -ErrorAction SilentlyContinue<br/> if ($lastCheck) { write-host "[Install-ModuleFromRepo] .psm1 Success ..." } else { <br/><br/> $moduleToImport = $installed.InstalledLocation + "\" + $installed.Name + ".psd1"<br/> write-host "[Install-ModuleFromRepo] Importing:" $moduleToImport<br/> Import-Module -Global -Name $moduleToImport -Force -WarningAction SilentlyContinue -ErrorAction SilentlyContinue<br/> $lastCheck = Get-Module -Name $moduleName -WarningAction SilentlyContinue -ErrorAction SilentlyContinue<br/><br/> if ($lastCheck) { write-host "[Install-ModuleFromRepo] .psd1 Success..." } else { <br/> write-host "[Install-ModuleFromRepo] Final check has failed..." ; <br/> $result = $false }<br/> }<br/> }<br/> return $result<br/>}</p>
</td>
</tr>
</tbody>
</table>
</li>
</ol>
</div>
</td>
</tr>
<tr>
<td>MongoDB Database Tools</td>
<td>https://www.mongodb.com/try/download/database-tools</td>
</tr>
<tr>
<td>.net 4.8</td>
<td>
<p>https://dotnet.microsoft.com/download/dotnet-framework/thank-you/net48-web-installer</p>
<p>Install .net 4.8 and reboot servers</p>
</td>
</tr>
<tr>
<td>UrlRewrite</td>
<td>https://www.iis.net/downloads/microsoft/url-rewrite</td>
</tr>
<tr>
<td>SQLPackage</td>
<td>
<p>Version 160 or newer is required for deploying DACPAC files to Azure SQL Servers. (currently installed version: 162.5.57.1)</p>
<p>Install DacFramework_v_162_5_57_1.msi</p>
</td>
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

![image](https://github.com/user-attachments/assets/ad686098-16bc-4081-9ecd-33e6ce917b1f)


<ol>
<li>add <strong><em>wsman/*</em></strong> and <em><strong>wsman/*.</strong></em> to the list</li>
</ol>
</li>
<li>Allow delegating Fresh Credentials with NTLM-only Server Authentication
<ol>
<li>add <em><strong>wsman/*.[PUT YOUR DOMAIN HERE] </strong></em>to the list of the servers</li>

![image](https://github.com/user-attachments/assets/e6e80405-c455-46d4-b6f6-153a93fd7076)


</ol>
</li>
</ol>
</li>
</ol>
