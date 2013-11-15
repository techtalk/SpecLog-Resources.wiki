You can develop custom plugins in .NET for the server and the client to provide addition synchronization or export mechanisms.

###Developing plugins

The SpecLog installation contains a tutorial for writing custom plugins in C#, that consists of:  

* documentation describing step-by-step how to develop a server plugin
* a git repository providing the code for each step

The [tutorial is published on GitHub](https://github.com/techtalk/SpecLog-Resources-PluginSample), consisting of a step-by-step description as well as git repository, that contains individual commits for each step.


###Deploying plugins

The SpecLog server searches by default for plugins in `%ProgramData%\TechTalk\SpecLog\Plugins`.
This locatin can be overwritten in `speclog.server.exe.config`.

The SpecLog client searches by default for plugins in `{ProgramDirectory}/Plugins`.