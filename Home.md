## Synopsis
SENITY is an emulator for smart energy deployments targeting city environments. It can emulate sites that contain a smart energy meter, smart energy devices and appliances. Its goal is to become a mininet-like tool promoting research in the respective field, making possible to evaluate algorithms, energy models and complete energy systems (e.g. for demand/response, pricing etc), in various city scenarios.

## Architecture
SENITY constis of the following entities: 
* Site: For the site we follow the "allInOne" approach where all of a site's entities are emulated in single process. 
* Emulation Manager: The Emulation Manager is responsible for setting up a particular scenario with a number of sites, devices and energy profiles.
* Communication Bus: All the entities interact through the Communication Bus, exchanging measurements and commands. 
* Console: Through Console a user is able to control an emulation scenario, e.g. by turning on and off devices and also get infomration regarding the sites, the devices and their status.
* UI:  UI presents various statistics.

## Operational Flow
The overall operation flow of SENITY is described below:
1. Site and device configurations in json format are created.
2. A scenario is defined in json, utilizing existing site and device configurations.
3. The emulator reads the scenario and creates the respective emulated entities (sites, devices).
4. The emulator passes through the communication bus the necessary conf info and configures the other software components.
5. The sites are initiated and start operating sending consumption data and reacting to commands.
6. Events (weather, time of day etc, on/off commands) are send by the emulator through the communication bus and the devices act accordingly.

## Configuration files
SENITY has a configuration file:
>  # this is the configuration file for senity
>  [General]
>  # the folder where device profiles are located
>  devices_folder = devices
>  # the folder where site descirptions are located
>  sites_folder = sites
>  # the file holding the log file, if empty logging is disabled
>  log_file = senity.log
>  # the waiting time for a console command, which interacts with the mqtt
>  console_cmd_waiting = 10
>  # the mqtt broker ip and port
>  mqtt_broker_ip = 127.0.0.1
>  mqtt_broker_port = 1883