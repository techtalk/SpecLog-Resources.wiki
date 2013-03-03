SpecLog determines the default parsing language for linked Gherkin files from the configured [[repository language|Repository-Settings]]. You should set the repository language to the default language fitting for your Gherkin files.

The configured locale of the repository will be also used to determine the Gherkin variant used when [exporting requirements to Gherkin](Exporting requirements to Gherkin).

Note that for some locales there are Gherkin translations defined which are rarely used. E.g. "English (Australia)" will map to an Australian variant of Gherkin, and not to the more commonly used standard English version of Gherkin.

SpecLog parses the Gherkin file in a different language, if it contains a direct language directive, e.g.:  
	#language: de  
	Funktionalität: Deutsches Gherkin File  
	Szenario: Erstes Szenario  
	...  