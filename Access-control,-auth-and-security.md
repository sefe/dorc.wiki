Currently Dorc app supports next access control granularities:

1) Access Control table for next Dorc objects: Environment, Project, Component (AD user\group)

2) Owner of Environment (name of AD user\group)

3) Delegated user of Environment (AD user\group, Endur user)

4) Roles (Admin, PowerUser, User), described here below:
<table>
<tbody>
<tr>
<td>&nbsp;</td>
<td>Admin</td>
<td>Poweruser</td>
<td>Normal user</td>
<td>Comments</td>
</tr>
<tr>
<td>Deploy</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>A:To any env<br />P:env only to which they have access to<br />N:env only to which they have access to</td>
</tr>
<tr>
<td>Monitor</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>same for everyone</td>
</tr>
<tr>
<td>Projects</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>A:Can create and edit any projects<br />P:Can create but edit only specific projects for which they have access<br />N:cannot create or edit any projects</td>
</tr>
<tr>
<td>Environments</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes/No</td>
<td>A:Can create and edit any environments<br />P:Can create for non-prod but edit only specific env for which they have access<br />N:Cannot create new env but edit the env for which they have access</td>
</tr>
<tr>
<td>Servers</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes/No</td>
<td>A:Can create and edit any servers<br />P:Can create for non-prod but edit only specific env for which they have access<br />N:Cannot create new server but edit the server for which they have access</td>
</tr>
<tr>
<td>Database</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Anyone can create a DB</td>
</tr>
<tr>
<td>Roles</td>
<td>No</td>
<td>No</td>
<td>No</td>
<td>No one should have access to create role</td>
</tr>
<tr>
<td>Ports</td>
<td>Error</td>
<td>Error</td>
<td>Error</td>
<td>currently this is not working</td>
</tr>
<tr>
<td>Users</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>anyone can create users</td>
</tr>
<tr>
<td>Daemons</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>anyone can create Daemons</td>
</tr>
<tr>
<td>Scripts</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>A:can update scripts<br />P:can update scripts for which they have access <br />N:cannot update(but if they specifically have access then yes)</td>
</tr>
<tr>
<td>Variables</td>
<td>Yes</td>
<td>Yes</td>
<td>No</td>
<td>A:can create and edit variables<br />P:can create for non-prod and edit variables for which they have access<br />N:cannot create but edit variables for which they have access</td>
</tr>
<tr>
<td>Global variables (with empty scope)</td>
<td>Yes</td>
<td>No</td>
<td>No</td>
<td>A:can create and edit variables<br />P:can create for non-prod but cannot add/edit/remove value<br />N:cannot nor create nor add/edit/remove values</td>
</tr>
<tr>
<td>Audit</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Anyone can view the audit page but which old and new values</td>
</tr>
<tr>
<td>About</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Anyone can view the about page</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
