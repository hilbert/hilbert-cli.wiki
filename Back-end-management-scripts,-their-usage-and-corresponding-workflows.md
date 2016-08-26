# Management scripts:
* General points
* Initial generation / testing environment
* Server side 
* Station side (for server-less mode)

## Management (server-side) back-end scripts:

* ALL low-level scripts take non-empty `STATION_ID` as the 1st argument and require proper station configurations folder `./STATIONS/STATION_ID/`
* Arguments coming AFTER the leading `STATION_ID` argument to server-side scripts will be forwarded AS IS to the corresponding command run on the station. 
* Exit codes may be as follows (see status.sh, others will be updated):
  * 0: success
  * 1: detected error which is not our fault (e.g. network / HW etc): user can try again
  * 2: error due to wrong usage of scripts / in config files or some assumption was violated. 
  * other positive values: something unexpected has happened.

* One also needs to capture both stdout and STDERR. 
* NOTE: Error messages (in STDERR) that are meant to be presented to users (admins) must be as informative as possible.


### Server-side:
* `start.sh STATION_ID [WAKE_UP_ARGS]` (tries to wake-up the station specified by `STATION_ID`)
* `docker.sh STATION_ID ARGS` (run "docker ARGS"  on the specified station via `./remote.sh STATION_ID docker ARGS`)
* `deploy.sh STATION_ID` (deploys the content of "./STATIONS/STATION_ID/" to the specified station via `scp` 
NOTE: deployment method may change in the future
* `prepare.sh STATION_ID` (prepare the system for the framework execution. To be run once after system boot-up)
* `luncher.sh STATION_ID COMPOSE_CMD_WITH_ARGS` (run `docker-compose COMPOSE_CMD_WITH_ARGS` on the remote station within corresponding configuration directory (e.g. `~/.config/dockapp/`) with all the deployed configuration files after reading all deployed configs. This is the basis for the following high-level wrappers:
  * `default.sh STATION_ID` # lunch all BG and FG apps on the specified station
  * `topswitch.sh STATION_ID APP2` # stop/kill the current FG app and start to APP2 + update remote lastapp.cfg
  * `finishall.sh STATION_ID # stop/kill all BG and FG apps on the
specified station

### Helpers: 
* `./forall.sh SERVER_SIDE_SCRIPT_BASENAME ADDITIONAL_ARGUMENTS_FOR_SCRIPT`: for all valid STATION_ID in ./STATIONS/list runs: `./SERVER_SIDE_SCRIPT_BASENAME.sh $STATION_ID ADDITIONAL_ARGUMENTS_FOR_SCRIPT`
  * NOTE: `forall.sh` may be replaced with argument to server-side scripts instead of leading station-id argument.
* `remote.sh STATION_ID CMD ARGS` (runs the command specified by `CMD ARGS` on the specified remote station via ssh. This is the main working-horse for the rest of management scripts.
NOTE: uses `SSH_OPTS` from Station configuration folder (see `station.cfg` and `access.cfg`) to do password-less command execution via `ssh`. 
  * NOTE: it is assumed that the station's user has (sudo password-less) permissions to run the commands.
* `remote_cmd.sh` - helper for the following scripts that will remotely run the deployed (with the same name) script (see `./template/*.sh`). Runs `./remote.sh ...`
* `remote_sbin.sh` - helper for the following scripts that will remotely run corresponding system command (based on `remote.sh`):
  * `reboot.sh STATION_ID [ARGS]` (run `sudo -n -P /usr/sbin/reboot ARGS` on the specified station)
  * `poweroff.sh STATION_ID [ARGS]` (run `sudo -n -P /usr/sbin/poweroff ARGS` on the specified station)
  * `shutdown.sh STATION_ID [ARGS]` (run `sudo -n -P /usr/sbin/shutdown ARGS` on the specified station)
  NOTE that these system commands require password-less permissions on the target system.


# Adding new station / Initial generation:

## Details on station configuration file `STATIONS/` StationID `/station.cfg` (under development)

see the current template in `dockapp/mng/templates/station.cfg`

* Generate initial configuration folder: `init.sh station [STATION_TYPE [ACCESS_METHOD]]`
  1. e.g. `init.sh new-station-id simple $DM` (station type/profile: `simple`)
  1. `DM=docker-machine init.sh new-station-id simple docker-machine` (same but for accessing it via `docker-machine`)
  * Refresh station configuration in case of template/station-side-scripts changes: `refresh.sh StationID`?

* transfer all the configs to corresponding station: `deploy.sh StationID` + 
port-deployment action: `prepare.sh StationID`

* start with default services and TOP GUI app.: `default.sh StationID`

* One can now add 'StationID' (by its fixed host-name or IP if static) to OMD (**local** URL: supernova.mfo.de/default) according to http://blog.unicsolution.com/2014/02/how-to-setup-omd-in-1-hour.html (section: Start Monitoring Target Hosts)


# Server side scripts:


## Front-end:

* To be done before front-end starts:
  1. `sync.sh` (to synchronize local cache `STATIONS/` with station configs & scripts from CMS) 

* Starting STATION means (in worst case):
  1. start.sh STATION   (wake-up or start the station)
  2. deploy.sh STATION (transfer configs and scripts to the station if update is necessary)
    * prepare.sh STATION  (do port-deployment action on the station)
  3. default_update.sh STATION (start all our services and GUI application + get lastapp.cfg)

* Switch GUI on STATION:
  1. topswitch_update.sh STATION app (switch  GUI app + get lastapp.cfg)

* Stopping STATION means: 
  1. `finishall.sh STATION` (stop / remove running docker containers) 
  2. shutting station down can be done with:
    * `shutdown.sh StationId -h now` (to power-off it) or
    * `shutdown.sh StationId -r now` (to reboot it)



# short general OVERVIEW of the current back-end management scripts and involved configuration files.

## Initialization (will create/refresh ./STATIONS/STATION_ID/* out of
./templates/*):

`./init.sh STATION_ID [STATION_TYPE [ACCESS_METHOD]]`

`./refresh.sh STATION_ID`

## Current configuration files and scripts (originally in ./templates/
and after transformation in each subfolder of ./STATIONS/, to be
deployed into '~/.config/dockapp/' on each station):

* station.cfg  # Main variables about the station. Should be set and
fixed forever.

NOTE: the rest of configs and scripts should be removed from here once
the development is finished.

* startup.cfg # determine BG & default FG out of station_type  (from
station.cfg)
* access.cfg # determine system access parameters for the station
* compose.cfg docker.cfg docker-compose.yml # determine station local
SW configuration (docker, X11, pulseaudio etc) for proper
docker-compose functioning
* luncher.sh finishall.sh default.sh prepare.sh topswitch.sh # actual
action handlers for the corresponding management backend scripts
described below.
* ptmx.sh # workaround for docker glitch. To be run by prepare.sh

## Old low-level front-end / proxy:

./www.sh # serves files and subfolders from current directory via
http://localhost:8080/
./bashttpd # frontend prototype handler with handlers described in
./bashttpd.conf
./mng.sh # start ./bashttpd to handle requests at
http://localhost:9000/ and www.sh to serve the content of ./STATIONS
