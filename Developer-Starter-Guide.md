<p>DORC or the Deployment Orchestrator is the main deployment engine for all applications in Gazprom.</p>
<p>The following prerequisites should be installed first:</p>
<ol>
<li><a href="https://nodejs.org/en/">Node.js</a> &amp; npm &gt;= <strong>16.6.1</strong></li>
<li><a href="https://code.visualstudio.com/download">VS Code</a> for Development of the website</li>
<li><a href="https://marketplace.visualstudio.com/items?itemName=runem.lit-plugin">LIT Plugin</a> for syntax highlighting</li>
<li>Visual Studio (Pro/Enterprise) <strong>ALWAYS RUN THIS AS ADMIN - certain features don't work outside of admin</strong></li>
</ol>
<p>There are five main components to DORC</p>
<ol>
<li>MVC Website + DOrc RefData WebAPI (C#)</li>
<li>Dorc WebAPI (C#)</li>
<li>Monitor Windows Service (C#)</li>
<li>Runner Windows Executable (C#)</li>
<li>Deployment Orchestrator Beta Website (HTML5 + lit-element)</li>
</ol>
<p>There is one DB that makes up the system</p>
<ol>
<li>DeploymentOrchestrator
<ol>
<li>Contains the security for access to the DORC system (AzMan)</li>
<li>Contains all the DORC configuration</li>
<li>Contains all the environments definitions that DORC uses for deployment</li>
</ol>
</li>
</ol>
<p>The source code is stored in a git repository at:</p>
<p><a href="https://github.com/sefe/dorc.git">https://github.com/sefe/dorc.git</a></p>
<p>SSH - <a href="mailto:git@github.com">git@github.com</a>:sefe/dorc.git</p>
<p><img title="Dev-QA - Group Shared Services &gt; Developer Starter Guide &gt; image-2025-4-25_8-52-5.png" draggable="false" src="/download/attachments/32852659/image-2025-4-25_8-52-5.png?version=1&amp;modificationDate=1745567525710&amp;api=v2" alt="" width="399" height="250" data-image-src="/download/attachments/32852659/image-2025-4-25_8-52-5.png?version=1&amp;modificationDate=1745567525710&amp;api=v2" data-unresolved-comment-count="0" data-linked-resource-id="596946621" data-linked-resource-version="1" data-linked-resource-type="attachment" data-linked-resource-default-alias="image-2025-4-25_8-52-5.png" data-base-url="https://wiki" data-linked-resource-content-type="image/png" data-linked-resource-container-id="32852659" data-linked-resource-container-version="8" data-location="Dev-QA - Group Shared Services &gt; Developer Starter Guide &gt; image-2025-4-25_8-52-5.png" data-image-height="701" data-image-width="1120" /></p>
<p>Please use Visual Studio 2019 or later to develop DORC</p>
<p>To Debug each of the various components, please follow the steps below</p>
<ol>
<li>MVC Website + WebAPI (C#)
<ol>
<li>Start the project: Deploy.Web</li>
</ol>
</li>
<li>Monitor Windows Service (C#)
<ol>
<li>Start the project: Deploy.Monitor</li>
</ol>
</li>
<li>Runner Windows Executable (C#)
<ol>
<li>Start the project: Deploy.Runner</li>
</ol>
</li>
<li>Deployment Orchestrator Website (HTML5 + lit-element)
<ol>
<li>Start the project: Deploy.Web</li>
<li>Start the project Deploy.Api</li>
<li>Run 'npm install' in the \<em>dorc-web-ui</em> folder</li>
<li>Run 'npm run serve' in the <em>\dorc-web-ui</em> folder</li>
<li>Open a web browser at <a href="http://localhost:4200">http://localhost:</a>8888/</li>
</ol>
</li>
</ol>
<p>If you'd like to continue please watch the following <a href="https://channel9.msdn.com/Events/Visual-Studio/Visual-Studio-2015-Final-Release-Event/Git-Branches-and-Policies-in-Team-Foundation-Server-2015">video on branching and pull requests</a></p>
<p><strong>Only DORC Owners can accept pull requests, so once you are ready to submit a change, please inform a DORC Owner team member for review and to accept your request.</strong></p>
<p>Finally, if you are planning on developing a feature, please request a Issue/PBI first before starting work as there is an existing backlog already which can be found <a href="https://tfs/tfs/shared/Deployment%20Orchestrator/_boards/board/t/Deployment%20Orchestrator%20Team/Issues">here</a></p>
<p>&nbsp;</p>