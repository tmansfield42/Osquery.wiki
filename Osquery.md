# Osquery Research - [Video](https://youtu.be/5IQI5kcFgcU)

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


# Installation

- Install osquery onto the machine

```
   sudo yum install osquery 

   sudo systemctl enable osqueryd 

   sudo systemctl start osqueryd 

```

- Configure [osquery.conf](https://documentation.wazuh.com/current/user-manual/capabilities/system-inventory/osquery.html) found at the link provided.


### Wazuh

- Make sure the osquery module is enabled in wazuh and looks for OSquery logs

![image](https://github.com/user-attachments/assets/f3f4aacb-1d5c-4ee5-b15a-039ca0f93b89)

- Restart wazuh-dashboard, wazuh-indexer and wazuh-manager

___

# Other Osquery features

| Function     | Input      |
| ------------- | ------------- |
| List all logged-in users | SELECT * FROM logged_in_users; |
| Check for active processes | SELECT name, pid, path FROM processes LIMIT 5; |
| Show listening network ports | SELECT * FROM listening_ports; |
| Get Installed packages (ex. RPM-based systems) | SELECT name, version FROM rpm_packages; |


# Pros & Cons of Osquery


| Pros     | Cons      |
| ------------- | ------------- |
| Lightweight service | Requires a SIEM such as Wazuh or Elastic to get maximum value |
| Easy to integrate | Potential security gaps |
| Open source & Free | Doesn't have automated response capabilities |
| Supports many OS's | Isn't easily scalable |
