You can connect to an existing [[shared repository]] hosted on a server with the [[/ScreenShots/MainMenuConnectToSharedRepository.png]] command on the client:

[[/ScreenShots/ConnectToSharedRepositoryDialog.png]]

You can browse all servers known to the client from the installed [[user access tokens|User-Token-File]]:

[[/ScreenShots/ConnectToSharedRepositoryDialogListServers.png]]

To list the repositories available on the server, you need to fill in the connection details and select "List repositories".

* The option "Secure connection" enables https. Refer to [[Secure-Server-Connection]] to learn more about using https.
* You require server access permission to list repositories. Refer to [[Server-Access-Management]] to learn more about controlling server access.
* You can only list repositories where you have access permission to. Refer to [[Repository-Access-Management]] to learn more about controlling repository access.

Select a repository to connect to and specify a "Repository file name", where SpecLog caches the shared repository locally when working with it on the client.
To connect to the shared repository again, you just need to open this repository file, which will automatically connect to the server to send and receive changes to the repository.