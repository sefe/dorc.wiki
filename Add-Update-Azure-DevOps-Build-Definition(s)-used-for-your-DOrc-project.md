<p>All Azure DevOps Build Definitions are linked to a DOrc Project via a piece of regex which DOrc uses to query Azure DevOps Server and retrieve your specific Build Definitions in your nominated Azure DevOps Projects as (DOrc &rarr; Reference Data &rarr; Projects) follows ....</p>
<p></p>
<p>Below is a sample regex looking for 3 different Build Definitions in a single regex query.</p>
<p> Regex query can be updated by setting the <code>TfsBuildRegex</code> field of your DOrc Project reference data using postman outlined &rarr; here 
<tbody>
<tr>
<td>
<pre>^BuildPipelineName.main|^Build.Pipeline.Name1</pre>
</td>
</tr>
</tbody>
</table>
<p>You can see below it retrieves Build Definitions from all the Azure DevOps Projects highlighted above</p>
<p>The Build Definitions are shown in the format &lt;Azure DevOps Project&gt;; &lt;Build Definition Name&gt;</p>
<p></p>