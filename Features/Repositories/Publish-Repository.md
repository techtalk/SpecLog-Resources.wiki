You can publish an existing [[stand alone repository]] with the [[/ScreenShots/MainMenuPublishRepository.png]] command on the client:

You need to have the existing stand alone repository open in the client in order to publish it.

[[/ScreenShots/PublishRepositoryDialog.png]]

Fill in server name (without any prefix) and fill in the port number. Enable the "Secure connection" option to use https as transport protocol.
Refer to [[Secure-Server-Connection]] to learn more about configuring https on the server.

### Unique Ids of repositories

The repository name of the server does not have to match the repository file name on the client. The repository has a unique id, which is preserved when publishing the repository, or having
the option "Keep identifiers" checked, when [[cloning the repository|Clone-Repository]].

### Publishing shared repositories on the server again under a different name

You can publish a shared repository on the server again under a different name, by [[cloning the repository|Clone-Repository]] and publishing it again on the server.