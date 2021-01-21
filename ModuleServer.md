### Publish a module onto the server

You can publish a module on the module server like this:

`anura --utility=publish_module --increment-version module_name`

The --server and --port will default to our module server so you normally won't specify them. --increment-version will automatically increment the least significant number of the version in the module's module.cfg before uploading. If the module server has the same or newer version already it will refuse to update the module on the server.

### Install a module from the server

`anura --utility=install_module [--force]` module_name`

Will connect to the module server and install the named module in your user directory. It will check the version you already have installed against the version on the server and only install it if the version on the server is newer. It will also send md5sums of any files you have locally and the server will only send files that have changed. Using the optional --force parameter will elide these optimizations and always install the module downloading all files from the server.

You can use the arguments --server and --port to configure the server that these commands connect to. The default is to connect to our argent lark server.

### Auto-update a module

If you have a module on the client you can use the parameter --auto-update-modul to have the module automatically check for updates whenever Anura is started with that module. Note that you can put this parameter in the module's module.cfg or in master-config.cfg to ensure users always stay up to date. This will cause a (usually very small) delay at startup that reports status on the console but doesn't have any GUI.

You can use the --auto-update-timeout setting to set the timeout for updates in milliseconds. Note that this will result in a timeout occurring if there is any pause of this duration while trying to update the module.

If it takes 3 seconds or more to update a module, a window will appear on the user's screen with a progress bar showing them how long it is taking to update.

### Updating Anura binaries from the module server

You can make Anura update its own binaries using the module server.

- Make a pristine directory tree containing all the files you want to replicate onto a user's machine when they update Anura. We will call this directory anura_image
- Choose an ID for the module. For instance, anura-windows might be the ID for Anura Windows binaries.
- In anura_image make a module.cfg file which contains the id of the module and a version number. e.g. `{ id: "anura-windows", version: [0,1] }`
- Upload a new version of the anura binaries to the server using this command: `anura --utility=publish_module --path-override /path/to/anura_image --increment-version anura-windows`
- Clients can use the command line parameters `--auto-update-anura=anura-windows` to automatically download new versions of binaries from the server.

Updating Anura will occur concurrently to updating the module. It will also share the --auto-update-timeout setting.

### Run the server

The module server can be run using the module_server utility:

`anura --utility=module_server --path /path/to/data --port 5000`

The --path argument should contain a path to a directory that the server may use to store its data. This directory should be empty to begin with and shouldn't be touched by other programs. The module server is designed to work only on Linux.
