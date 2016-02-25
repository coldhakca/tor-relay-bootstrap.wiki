# ToDo List

Add "Arm" support?

The _anonymizing relay monitor_ (arm) is a CLI status monitor for Tor. This functions much like top does for system usage, providing real time statistics for:

-Resource usage (bandwidth, cpu, and memory usage)  
-General relaying information (nickname, fingerprint, flags, or/dir/controlports)  
-Event log with optional regex filtering and deduplication  
-Connections correlated against tor's consensus data (ip, connection types, relay details, etc)  
-Torrc configuration file with syntax highlighting and validation

    apt-get install tor-arm