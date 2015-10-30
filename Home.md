Welcome to the dockapp wiki!

## Getting Started:

* Get a clean repository: `git clone https://github.com/malex984/dockapp.git`
* Choose necessary images according to the main readme (e.g. `demo`, `kivy`, `kiosk`, `chrome`, `iceweasel`)
* for each of them do: 
* `cd` into corresponding sub-directory of your checkout and run `make pull` (in case of custom changes use `make build` after pulling _parent_ image)

## Howto Run/Test images:

### Preparation

It is strongly recommended to add your user into the following groups: `video`, `audio`, `docker`, `input`.

For example with 
```
gpasswd -a `whoami` video && gpasswd -a `whoami` audio && gpasswd -a `whoami` docker && gpasswd -a `whoami` input
```

### Customization

Two ways:
* choose `LIBGL CUSTOMIZATION` from the main menu, or
* `cd` into `/dummy` sub-directory of your checkout and run `make check`

**Note**: be prepared to choose which one of your ALSA-card devices has to be the default one.

Currently _customization_ creates `/tmp/OGL.tgz` with some pre-configuration and OpenGL-related things depending on your currently loaded kernel modules for GPU.

**Note**: you may store OGL.tgz locally and copy it into `/tmp/` in order to avoid running this step more than once (e.g. if rebooting you system cleans `/tmp/`).

**Note**: in what follows it will be assumed that you have already customized for you host system

### `make check` (for chosen image)

* pull or build the image
* `cd` into corresponding sub-directory of your checkout 
* run `make check`.

**Note**: it is often easily possible to change what is executed inside image by changing make variables `CMD` or `ARGS` etc. Please read the corresponding `Makefile` for details in each individual case.

### Run :demo

* Pull or build `:demo` in addition to all the images you are planning to use for demonstration
* `cd` into `/demo` sub-directory of your checkout 
* run `make check`

**Note**: it will be assumes that you have already set all necessary settings beforehand

### Run `runme.sh` 

One can get it as follows: 
```
wget -q -nc -c -O settings https://raw.githubusercontent.com/malex984/dockapp/master/main/settings
wget -q -nc -c -O runme.sh https://raw.githubusercontent.com/malex984/dockapp/master/runme.sh
```

**Note**: `settings` has to be located alongside with `runme.sh`

Running `runme.sh` will result in pulling and running only necessary images while seeing all
technical details with an option to change current environment settings from main menu. 

Customization procedure is performed via choosing `LIBGL_CUSTOMIZATION`.
Current environment settings can be changed after choosing `CHANGE_SETTINGS`.
One can open bash shell in the `:main` with `Bash_in_MainGlueApp`

**TODO**: list of services, settings and dependencies

After starting all the necessary services, customization and configuration one can choose `DEMO` to go on with a presentation.



## Docker problem with PTMX:

Please either start :ptmx service with a wrokaround or follow https://github.com/malex984/dockapp#x11-would-not-create-a-new-terminal-with-the-following-error-message