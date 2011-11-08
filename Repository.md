A repository is used to store requirements.

A repository can be stand-alone or shared.

Stand-alone repositories are single files that can be opened on any client.

Shared-repositories are hosted on a SpecLog server. Clients can connect to a shared repository and download a copy that is stored in a local repository file. Changes to the shared repository are always applied first to the local repository and then synchronized to the server in the background. You can work offline with a shared repository and all changes will be synchronized to the server (and other clients connected) when you connect again to the network.

To create a shared repository, you can publish any stand-alone repository to an existing server.

To connect to a shared repository, connect to the server, select the repository, and specify a local file name where the client keeps a local copy of the shared repository for working with it. If you want to reopen a shared repository, you just need to open your local copy, to spare downloading the whole repository again from the server. If you delete your local repository, any changes not synchronized to the server yet will be lost. However, you can initialize a fresh local copy of a shared repository any time again from the server.

You can also clone a shared repository any time to create a stand-alone copy of that repository, that will not synchronize changes with the server anymore. Clone can be also used to save a snapshot from the server repository for archiving purposes.