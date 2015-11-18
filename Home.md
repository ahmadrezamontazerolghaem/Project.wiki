## Welcome to the Asterisk-with-new-Kernel wiki!
### Module in this Asterisk:

Each module should have a specific structure and its functions should be defined in a standard manner.
Each module should have a structure of module_exports type which consists of module name, module version that should be consistent with software core version, some flags which are required for using any types of functions and parameters.

•	cmd_export_t: a pointer structure pointing to a cmd function in the module capable of being called in routing block.

•	param_export_t: a pointer structure pointing to a parameter defined in the module that can be adjusted using modparam command in the configuration file.

•	proc_export_t: sometimes a worker process it is required for some special managements of SIP traffic. The specifications of such a process are defined in this structure and its function context is defined in the module code.

There exist some types of structures in module_exports structure:

•	init_function and destroy_function: These two functions must be defined in the module certainly. The init function is called upon loading the module. In this function there is capability of allocating shared memory to variables, assigning lock to prevent from simultaneously accessing to a single variable and also calling register_timer function which provides running some specified functions periodically in specific intervals. The destroy function is called when unloading a module.

•	child_init_function: This function is called upon forking a worker process.

•	cmd_function: this type of functions is used for exporting to configuration file and being called in routing block section.

•	fixup_function: This function is used to pre-compile parameters in startup phase.

•	free_fixup_function: This function is used for freeing up the structures related to processes after compilation.

•	Response_function: This function consists of other functions, structures and data types such as register_timer which is used in the module code.

![](https://freeswitch.org/confluence/download/attachments/6587388/fs_default_config.jpg?version=1&modificationDate=1418407552160&api=v2)
The overall structure of a configuration file in Asterisk