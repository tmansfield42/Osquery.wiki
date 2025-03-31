# Osquery Research

Osquery is a query tool that was developed by Facebook, there are two forms it comes in, the daemon process and the shell.
___

### **osqueryi (Interactive Shell)**:

- A command-line tool used for ad-hoc queries.

- Ideal for quickly checking system states and experimenting with queries.

### **osqueryd (Daemon Process)**:

-The always-running background service.

-Allows you to schedule recurring queries.

-Writes query results and event logs to files (or syslog), making them accessible to your logging or SIEM solution (Wazuh).


# General Setup & Main Functions


- **Install the OSQuery binaries** on your system (Linux, Windows, or macOS).


- **Configure OSQuery (via osquery.conf)**, specifying which queries to run and how often to run them.


- **osqueryd runs continuously** in the background, collecting data based on your scheduled queries.


- **Logs/results are stored** in one of the supported logging targets—could be local files, syslog, or even custom endpoints.


- You analyze or **forward the logs to a central solution** (like Wazuh) for alerting, correlation, and archiving.




