A repository is used to store [[requirements|Requirement]] that can be mapped on [[workspaces|Workspace]].

A repository can be [[stand-alone|Stand alone Repository]] or [[shared|Shared Repository]]:  
- You can publish a stand-alone repository to become a shared repository.  
- You can clone a shared repository to become a stand-alone repository.

Repositories are stored in a repository files with the `.speclog` extension. These files can be opened by the SpecLog client. A repository files is an SQLite database containing all data in the SpecLog repository. If the repository is shared, the repository file also contains a link to the SpecLog server hosting the repository in addition to the local cache of the shared repository.