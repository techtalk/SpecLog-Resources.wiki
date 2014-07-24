_Note:_ The GIT plugin currently only supports authentication with username/password over http and https. SSH authentication is not supported at the moment.

The plugin clones and regularly fetches the configured git repository to a folder in the SpecLog Server. The linked Gherkin files will be synchronized to the shared SpecLog repository from this folder based on the Gherkin file paths (relative to the git repository root) specified when linking a Gherkin file.

If you have configured SpecLog to synchronize the requirements with TFS work items and the TFS project uses git source control, you have to configure this plugin as well in order to synchronize the Gherkin files. When linking the file, you have to chose `Git repository` as link type.

## Configuring the plugin

### Remote Location

The git clone URL has to be specified here, e.g. `https://github.com/techtalk/SpecFlow.git`.

### Repository Path

This setting should contain a folder path on the SpecLog server, that the plugin will use to checkout the git repository. If the folder does not exist, the plugin will create it. If the folder already exists, it has to be empty initially. The plugin will initialize this folder as a git repository.

_Note:_ If a non-empty folder is specified, the following error will be reported in the event log of the SpecLog Server:

```
[Error] The plugin 'SpecLog.GitPlugin' (repo: 0d1c903a-c4e3-4cdd-994d-1f5b5da0bdd7) failed to start: 
LibGit2Sharp.LibGit2SharpException: An error was raised by libgit2. Category = Invalid (Error).
'C:/speclog/git' exists and is not an empty directory
```

### Branch

The git remote branch name has to be specified here, e.g. `master`.

### Update Interval

The polling interval in minutes.

### Git User

The user credential to be used to access the git repository (read-only), for non-public repositories.

For accessing git repositories in TFS, you should specify the user name in `DOMAIN\user` form. If the user name is not specified, the plugin tries to access the TFS git repository with the SpecLog service user credentials.

## Linking a Gherkin file

The _Link Gherkin File_ button can be used to link a Gherkin file from a synchronized git repository. In the dialog, the `Git repository` has to be selected as a provider and the file path of the Gherkin (.feature) file has to be specified as path. The path has to be relative to the git repository root folder, e.g. `src\Specs\MyFeature.feature`. Both forward (`/`) and backslash (`\`) can be used in the path.

_Note:_ While it is practical to take the file path from a local clone of the git repository, the plugin synchronizes the Gherkin files from the remote git repository, so you have to push changes in the Gherkin files in order to be visible in SpecLog. 

After linking a gherkin file, you might need to wait a few minutes to see the linked result.
