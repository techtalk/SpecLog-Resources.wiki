Access to [[shared repositories|Shared-Repository]] can be  managed individually for each [[user registered on the server|Server-Access-Management]].

###Repository roles and permissions

Access permissions to a repository depend on the configured repository role for the user:  

<table>
<tr><th>Repository role</th><th>Permissions</th></tr>
<tr>
  <td>regular</td>
  <td>access to the repository (read/write data)<br/>
       see the repository in the list of server repositories</td>
</tr>

<tr>
  <td>admin</td>
  <td>access to the repository (list, read/write data)<br/>
      see the repository in the list of server repositories<br/>
      rename or delete the repository on the server<br/>
      manage repository permissions and roles for the repository<br/>
      [[configure server plugins]] for the repository (from SpecLog client only)
  </td>
</tr>

<tr>
  <td>none, the user has [[server admin role|Server-Access-Management]]</td>
  <td>rename or delete the repository on the server<br/>
      see the repository in the list of server repositories<br/>
      manage repository permissions and roles<br/>
      [[configure server plugins]] for the repository (from SpecLog client only)
  </td>
</tr>

<tr>
  <td>none, the user has [[server regular role|Server-Access-Management]]</td>
  <td>no access, the repository is also not visible to the user when browsing the server
  </td>
</tr>

</table>

Note: Users publishing or creating a repository on the server automatically become granted the admin role for that repository.

###Managing repository permissions

Repository permissions can be managed through the SpecLog client as well as through the SpecLog.AccessManager command line tool.

####Managing repository permissions using the SpecLog client

You can use the Manage Repositories command from the client main menu (![Manage Repositories Command](/ScreenShots/ManageRepositoriesCommand.png)) to connect to the desired server and manage repository permissions:

![Manage Repositories Command](/ScreenShots/ManageRepositoriesDialog.png)

You can also [[configure the server plugins|Configure-Server-Plugins]] from this dialog for repositories you have access to.

####Managing repository permissions using the SpecLog.AccessManager command line tool

You can also use the SpecLog.AccessManager command line tool to list, grant or revoke repository access permissions.

In order to manage permissions, you need to provide a user token file that has sufficient permissions for the server and repository. By default an `admin.sltoken` file is expected in the startup directory, or you can explicitly specify another token file path using the `/adminToken:` parameter.

Like the SpecLog client, the command line tool has to have network access to the SpecLog server service, and the network name of the user token file used has to match the `SpeclogServerUrl` value configured in the `SpecLog.AccessManager.exe.config` file name.

To find out more about specific commands, use:  
`>SpecLog.AccessManager.exe help`
