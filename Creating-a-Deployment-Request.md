
<p>When you're creating a deployment request in DOrc for your application you will at a minimum need...</p>
<ol>
<li>DOrc Project Name &rarr; Project Selection</li>
<li>DOrc Environment Name &rarr; Environments</li>
<li>Azure DevOps Server Project Name &rarr; Build Definitions</li>
<li>Azure DevOps Server Build Definition Name &rarr; Build Definitions</li>
<li>Azure DevOps Server Build Name &rarr; Builds</li>
</ol>
<p>NB: the Build Definitions are in the format: <em>&lt;Azure DevOps Server Project Name&gt;; &lt;Azure DevOps Server Build Definition Name&gt; </em>this can be seen in the highlighted are below</p>
<p></p>

![image](https://github.com/user-attachments/assets/85be088b-48fa-4ca2-9769-e22b2876324f)

<ol>
<li>Select your deployment options as above.</li>
<li>Select your components that you'd like to deploy</li>
<li>When you have selected all of these, your request can be created using the 'Deploy' button and then a request ID will be shown which can be used to track you request on the deploy status page http://yourDORCportral/monitor-requests
 </li>
</ol>
