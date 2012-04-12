A repository is used to store [[requirements|Requirement]] that can be mapped on [[workspaces|Workspace]].

A repository can be [[stand-alone|Stand alone Repository]] or [[shared|Shared Repository]]:  
- You can publish a stand-alone repository to become a shared repository.  
- You can clone a shared repository to become a stand-alone repository.

Repositories are stored in a repository file, which has a _.speclog_ extension, and can be opened with the SpecLog client. The repository file is a SQLite database and contains all data of the stand-alone SpecLog repository. In case of a shared repository, the repository file contains a link to the SpecLog server, where the shared repository is hosted, and a local cache of the data from the shared repository.