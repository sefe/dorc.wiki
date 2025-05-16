<table><colgroup><col /><col /></colgroup>
<tbody>
<tr>
<th>Privileges</th>
</tr>
<tr>
<td>Azman Admin</td>
</tr>
<tr>
<td>Azman PowerUsers</td>
</tr>
<tr>
<td>Azman Requesters</td>
</tr>
<tr>
<td>Azman Viewers</td>
</tr>
<tr>
<td>Azman Configs</td>
</tr>
<tr>
<td>Environment Owner</td>
</tr>
<tr>
<td>Environment Delegate</td>
</tr>
<tr>
<td>Environment User</td>
</tr>
<tr>
<td>AccessControl Read</td>
</tr>
<tr>
<td>AccessControl Write</td>
</tr>
</tbody>
</table>
<table><colgroup><col /><col /><col /><col /><col /></colgroup>
<tbody>
<tr>
<th colspan="1">Controller</th>
<th colspan="1">Method</th>
<th>Endpoint</th>
<th>Privilege</th>
<th>Notes</th>
</tr>
<tr>
<td rowspan="3">
DelegatedUsers
</td>
<td colspan="1">
get
</td>
<td>
/DelegatedUsers/GetUnallocatedUsers
</td>
<td>None</td>
<td>Gets a list of all users that are not assigned as delegated users</td>
</tr>
<tr>
<td colspan="1">
delete
</td>
<td>
/DelegatedUsers
</td>
<td>Azman Admin + Environment Owner</td>
<td>Remove delegated user</td>
</tr>
<tr>
<td colspan="1">
post
</td>
<td>
/DelegatedUsers
</td>
<td>Azman Admin + Environment Owner</td>
<td>Create delegated user</td>
</tr>
<tr>
<td rowspan="4">
MakeLikeProd
<br /><br /><br /></td>
<td colspan="1">
get
</td>
<td>
/MakeLikeProd/DataBackups
</td>
<td>None</td>
<td>Gets a list of the endur backups usable for an MLP</td>
</tr>
<tr>
<td colspan="1">
get
</td>
<td>
/MakeLikeProd/NotifyEmailAddress
</td>
<td>None</td>
<td>Gets your email address for notification</td>
</tr>
<tr>
<td colspan="1">
get
</td>
<td colspan="1">
/MakeLikeProd/MlpEnvironments
</td>
<td colspan="1">Azman Admin + Environment Owner</td>
<td colspan="1">Gets the list of available environments you can execute an MLP on</td>
</tr>
<tr>
<td colspan="1">
put
</td>
<td colspan="1">
/MakeLikeProd
</td>
<td colspan="1">Azman Admin + Environment Owner</td>
<td colspan="1">Execute a Make Like Prod for an environment</td>
</tr>
<tr>
<td colspan="1">
ResetAppPassword
</td>
<td colspan="1">
put
</td>
<td colspan="1">
/ResetAppPassword
</td>
<td colspan="1">None</td>
<td colspan="1">Reset's the User's application password (Only works for Endur environments and the user must be listed as an app user in the environment)</td>
</tr>
</tbody>
</table>