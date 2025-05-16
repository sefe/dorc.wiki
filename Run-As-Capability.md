<h1>Account Properties</h1>
<p>The following properties are the properties in DORC that are used to control the deployment accounts...</p>
<h1>Non Production Properties</h1>
<p><code>DORC_NonProdDeployPassword 
 DORC_NonProdDeployUsername</code></p>
<h1>Production Properties</h1>
<p><code>DORC_ProdDeployPassword 
DORC_ProdDeployUsername</code></p>
<h1>Live Accounts</h1>
<p>If you would like to use a different account for deployment than the standard accounts of..</p>
<p><code>create your own Non Prod deploy account</code></p>
<p><code>create your own Prod deploy account</code></p>
<p>then you can override them per environment (DO NOT SET THE DOMAIN IN THE PROPERTY)</p>
<h1>Local Security Policy</h1>
<p>The local account that is running your app must have these privileges enabled in the Local Security Policy (Local Policies-&gt;User Rights Assignment):</p>
<ul>
<li>Act as part of the operating system</li>
<li>Create a token object</li>
<li>Log on as a batch job</li>
<li>Replace a process level token</li>
</ul>