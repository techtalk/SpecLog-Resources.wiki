You can develop custom plugins in .NET for the server and the client to provide additional synchronization or export mechanisms.

###Developing plugins

The SpecLog installation includes a tutorial on writing custom plugins in C#, consisting of:

* Step-by-step documentation describing how to develop a server plugin
* A git repository providing the code for each step

The [tutorial is published on GitHub](https://github.com/techtalk/SpecLog-Resources-PluginSample), consisting of a step-by-step description as well as git repository, that contains individual commits for each step.


###Deploying plugins

By default, the SpecLog server searches for plugins in `%ProgramData%\TechTalk\SpecLog\Plugins`.
You can specify an alternative location in `speclog.server.exe.config`.

By default, the SpecLog client searches for plugins in `{ProgramDirectory}/Plugins`.