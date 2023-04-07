# Launch Arguments
When executing the shell there are a few arguments that you can pass. They override the respective values found in the config.toml file.

* -conf_path (or -c) : Specify the location of the config.toml file
* -verbose (or -v) : Indicates level of debugging messages.The levels are in ascending order:{NONE,ERROR,WARNING,INFO,DEBUG}. (default "ERROR")
* -unity_url (or -u) : Specify the Unity URL
* -api_url (or -a) : Specify API URL
* -analyser (or -s) : Dictate if the Shell shall use the Static Analyser before script execution (default "true")
* -api_key (or -k) : Specify a JWT key for authenticating with the API
* -listen_port (or -l) : Specify on which port the CLI should use to listen for Unity messages
* -history_path (or -h) : Specify location of the .history file
* -file (or -f) : Launch the shell as an interpreter by only executing an OCLI script file
help : Display help prompt explaining all possible flags
You may launch the CLI to execute an OCLI file (OCLI script ending with .ocli) automatically,and after execution the CLI will exit. By providing a path to the file as an argument via the '-f' or '-file' flag. Finally this help message may be accessed by providing --help or any other unrecognised argument.