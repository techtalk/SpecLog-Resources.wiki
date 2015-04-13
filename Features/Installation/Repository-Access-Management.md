Access to [[shared repositories|Shared-Repository]] can be  managed individually for each [[user registered on the server|Server-Access-Management]].

###Repository roles and permissions

Access permissions for a repository depend on the repository role configured for the user:

<table>
<tr><th>Repository role</th><th>Permissions</th></tr>
<tr>
  <td>regular</td>
  <td>Access to the repository (read/write data)<br/>
       See the repository in the list of server repositories</td>
</tr>

<tr>
  <td>admin</td>
  <td>Access to the repository (list, read/write data)<br/>
      See the repository in the list of server repositories<br/>
      Rename or delete the repository on the server<br/>
      Manage repository permissions and roles for the repository<br/>
      Start/stop [[plugins|server-plugins]] for the repository (from SpecLog client only)
  </td>
</tr>

<tr>
  <td>none, the user has [[server admin role|Server-Access-Management]]</td>
  <td>Rename and delete the repository on the server<br/>
      See the repository in the list of server repositories<br/>
      Manage repository permissions and roles<br/>
      Start/stop and configure [[plugins|server-plugins]] for the repository (from SpecLog client only)
  </td>
</tr>

<tr>
  <td>none, the user has [[server regular role|Server-Access-Management]]</td>
  <td>No access, and the repository is not visible to the user when browsing the server
  </td>
</tr>

</table>

**Note:** Users publishing or creating a repository on the server are automatically granted the admin role for that repository.

###Managing repository permissions

You can manage repository permissions from both the SpecLog client and the SpecLog.AccessManager command line tool.

####Managing repository permissions using the SpecLog client

You can use the Manage Repositories command from the client main menu ([[/ScreenShots/ManageRepositoriesCommand.png]]) to connect to the desired server and manage repository permissions:

[[/ScreenShots/ManageRepositoriesDialog.png|alt=Manage Repositories Command]]

You can also [[configure the server plugins|Server-Plugins]] from this dialog for repositories you have access to.

####Managing repository permissions using the SpecLog.AccessManager command line tool

You can use the SpecLog.AccessManager command line tool to list, grant or revoke repository access permissions.

In order to manage permissions, you need to provide a user token file that has sufficient permissions for the server and repository. By default, a file with the name `admin.sltoken` is expected in the startup directory; you can explicitly specify another token file path using the `/adminToken:` parameter.

Like the SpecLog client, the command line tool requires network access to the SpecLog server service, and the network name of the user token file used has to match the `SpeclogServerUrl` value configured in the `SpecLog.AccessManager.exe.config` file name.

For more information on specific commands, enter:
`>SpecLog.AccessManager.exe help`
