
The GIT plugin currently only supports authentication with username/password over http and https. SSH authentication is not supported at the moment.

will just clone repo without checking it out

when it tries to sync, then it will check out

there should be a .git folder -> first link file

location is relative path based on checkout path

when using TFS GIT, you also need to configure this plugin.
when linking the feature file, you're specifying the type of plugin to use for sync

----

configuring the plugin

Repository Path
server on the folder, which the plugin uses internally, maybe can be even left empty and we use a temp location then, needs to be empty initially! plugin exception-> clean it up ()
12/5/2013 10:34:29 PM: [Error] The plugin 'SpecLog.GitPlugin' (repo: 0d1c903a-c4e3-4cdd-994d-1f5b5da0bdd7) failed to start: LibGit2Sharp.LibGit2SharpException: An error was raised by libgit2. Category = Invalid (Error).
'C:/speclog/git' exists and is not an empty directory
   at LibGit2Sharp.Core.Ensure.HandleError(Int32 result)
   at LibGit2Sharp.Core.Proxy.git_clone(String url, String workdir, GitCloneOptions opts)
   at LibGit2Sharp.Repository.Clone(String sourceUrl, String workdirPath, Boolean bare, Boolean checkout, TransferProgressHandler onTransferProgress, CheckoutProgressHandler onCheckoutProgress, Credentials credentials)
   at SpecLog.GitPlugin.Server.GitRepositoryGherkinFileProvider.<GetRepository>b__0(Credentials cred)
   at SpecLog.GitPlugin.Server.GitRepositoryGherkinFileProvider.NetworkOperation(Action`1 action)
   at SpecLog.GitPlugin.Server.GitRepositoryGherkinFileProvider.GetRepository()
   at SpecLog.GitPlugin.Server.GitRepositoryGherkinFileProvider..ctor(ILogger logger, IGitRepositoryGherkinFileProviderConfiguration configuration)
   at SpecLog.GitPlugin.Server.GherkinFileGitPollingSynchronizerFactory.CreateSynchronizer(IGherkinFilePollerConfiguration pollerConfiguration, IGitRepositoryGherkinFileProviderConfiguration providerConfiguration)
   at SpecLog.GitPlugin.Server.GitGherkinLinkProvider.Start(GitPluginConfiguration config)
   at SpecLog.GitPlugin.Server.GitPlugin.OnStart()
   at TechTalk.SpecLog.Server.Services.PluginInfrastructure.PluginRuntime.StartPlugin(PluginEnvironment pluginEnvironment).
 
 
 ---
 linking a gherkin file
 
 local git repository c:\git\myProject
 link file c:\git\myProject\Specs\MyFeature.feature
 
 path to enter into link dialog: Specs\MyFeature.feature
 SpecLog does not care about the client path, this is just an example