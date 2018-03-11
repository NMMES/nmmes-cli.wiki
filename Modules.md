### List of available modules
Go to https://www.npmjs.com/search?q=nmmes-module-&page=1&ranking=optimal

### Installing Modules
Always be sure to install compatible module versions by installing a module with the correct version. To do this first check the module version supported by NMMES-cli by running the `nmmes --version` command, then install a module with the specified version. For example if my NMMES-cli's module version was `0` and I wanted to install the he-audio module, I would run `npm install --global nmmes-module-he-audio@0`.


### Developing Modules
There are several things to keep in mind when developing modules. Here is a list of *gotchas* to keep in mind.
* NMMES-cli only installs modules that match it's internal `Module.MODULE_VERSION` constant. The `Module.MODULE_VERSION` constant is incremented whenever a breaking change is incorporated to the module system. This means if you decide that you module has undergone a radical redesign and needs a major version bump... too bad :P. Bumping your major version to 2 when NMMES-cli's internal `Module.MODULE_VERSION` constant is 1 is going to prevent users from installing your module.