### Installing Modules
**Don't**. NMMES-cli manages and installs modules for you depending on the module listed by the `--modules` command line option.


### Developing Modules
There are several things to keep in mind when developing modules. Here is a list of *gotchas* to keep in mind.
* NMMES-cli only installs modules that match it's internal `Module.MODULE_VERSION` constant. The `Module.MODULE_VERSION` constant is incremented whenever a breaking change is incorporated to the module system. This means if you decide that you module has undergone a radical redesign and needs a major version bump... too bad :P. Bumping your major version to 2 when NMMES-cli's internal `Module.MODULE_VERSION` constant is 1 is going to prevent users from installing your module.