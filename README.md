./jailservice --help

 NAME: 
	Automatic Jail Service With CHROOT and PID namespaces. Version-0.0.1

 SYNOPSIS: 
	Usage ./jailservice  start|stop|restart|reload|menu|--help|--version|-v .

 DESCRIPTION: 
	Creates the entire "jail" environment necessary to confine a user with "chroot + PID_NameSpace." It sets up an initial jailed user "guest" that accepts SSH logins. It also allows for the addition of new users to the "jail" environment.

 PARAMETERS: 

	start	 It initiates the "jail" service by creating all necessary variables, establishing the "guest" user, mounting the file system, and populating the "jail" environment within "/mnt/jail". It also creates or restores (if necessary) the executables "/bin/jailsh", "/usr/sbin/chrootsh", and "/etc/sudoers.d/jail".

	stop	 It shuts down the "jail" service, terminates ALL processes running within the "jails" and unmounts all --bind file systems used by the service. After a "stop" command no user with the "jailsh" shell will be able to log in or execute any programs.

	stop	 Shuts down the entire "jail" environment much like the "stop" command and then restarts it. During this process, all programs running inside the "jail" will be terminated.

	stop	 Similar to a "restart" but it does NOT terminate running programs. It recreates or restores the settings of the "jail" environment.

	menu | --help	 Displays this message.

 EXTRA: 

	ADD NEW JAILED USER (three steps):
	 1 - Create a new user with the "/bin/jailsh" shell on the system and set your password. (#useradd -m -s /bin/jailsh newuser ; #passwd newuser).
	 2 - Move the home directory into the "jail". Do not create it directly inside the jail, create it in "/home" as usual, and then move it. (#mv -fv /home/newuser /mnt/jail/home/).
	 3 - Reload or restart the service (#./jailservice reload).

 OBSERVATION: 
	 Don't forget to set a password for the "guest" user after running "./jailservice" for the FIRST TIME. Also, remember to set passwords for any new users, should you decide to add them to the jail.

 UNINSTALL:
 
	As of now, the uninstallation is manual. 
	 1 - Stop the service (#./jailservice stop). <-- Don't forget this! 
	 2 - Delete the files "/bin/jailsh" , "/usr/sbin/chrootsh" , "/etc/sudoers.d/jail" and "./jailservice". 
	 3 - Move the contents of "/mnt/jail/home/" to a safe location, and then you can delete the entire "/mnt/jail" folder. 

 AUTHOR: 
	 Giovani Souza - 2026-12 - mgm@thehackers.space
