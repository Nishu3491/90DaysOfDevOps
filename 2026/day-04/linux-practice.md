## Linux Practice: Processes and Services

Run and record output for at least 6 commands
Include 2 process commands (ps, top, pgrep, etc.)
1. ps aux - checked this command, it is used to display the the list of running processes
2. top - shows real time view of the running processes
3. pgrep - it is used to filter the running process based on name, for eg, pgrep bash will filter the processes running by the name bash
   
Include 2 service commands (systemctl status, systemctl list-units, etc.)
1. systemctl status - it is used to check the status of any service
2. systemctl list-units - used to list all currently loaded systemd units, such as services, sockets, devices, mounts and timers.
   
Include 2 log commands (journalctl -u <service>, tail -n 50, etc.)
1. journalctl -u service - shows the logs of a service
2. tail -n 50 - shows the last 50 lines of the logs
   
Pick one service on your system (example: ssh, cron, docker) and inspect it
1. Checked on the cron service, installed cron, checked its status, checked its logs too.
   
Troubleshooting steps:
1. check status first
2. check the logs
3. find whats causing the error or problem
4. fix it
