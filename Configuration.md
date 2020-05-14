Configuring Influo is extremely easy. Simply create a file called `config.json` and insert your procedures. If you want an example configuration there is an `example-config.json` file in the `examples` folder. Below are descriptions for each possible key in the configuration.

Root:
* `update_interval` - Interval to check all git repositories in seconds
* `log_level` - Types of logs to display (from lowest to highest: error -> warn -> info -> debug)
* `default_deploy_path` - Path to download repositories to if no explicit path is set for a procedure

Projects array (`projects`) should contain an object with:
* `url` - Git URL without explicit authentication

Procedures array (`project.procedures`) should contain an object with:
* `name` - Name of procedure for logs and moderation
* `commands` - Array of strings with commands to run for each branch (from 0 -> length - 1)
* `environment` - Environment type this procedure is running in (generally `production` or `development`)
* `condition` - Must be set to `automatic` (Means the procedure will run automatically if an update is detected)
* `deploy_path` - Path to download repositories to (overrides root deploy path)
* `branches` - Repository branches this procedure applies to
* `log` - Logging format for child processes that qualify for this procedure