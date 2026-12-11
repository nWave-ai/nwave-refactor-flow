# nwave-refactor-flow

The refactoring flow of nWave as a plugin: the express-refactor flow and the review rows of its refactor list.
It carries data only. Its checks are named in the flow and run by nWave.

The plugin is the folder `plugin/`: plugin.toml (name, version), express-refactor.toml (the flow), refactor-rows.toml
(the review rows). The rest of the repository (this file, tests) is not part of the plugin.
