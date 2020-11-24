This is a quick guide to setting up the Labrad manager and your first node.

Currently, the Labrad manager is setup and running on the main control computer ("bialkali"). In the unfortunate event that this computer dies, these instructions should be sufficient for getting Labrad running again. These instructions can also be used to setup an independent Labrad testbed for debugging new servers, etc.

1. Install pylabrad and anything other python packages you need: `pip install pylabrad`

2. Install the [Labrad manager](https://github.com/labrad/scalabrad). To do this, download the latest version of the binary distribution [here](https://bintray.com/labrad/generic/scalabrad#files) and extract somewhere (e.g., `~/labrad`). The manager needs Java to run, so install Java if needed: `sudo apt install openjdk-8-jdk`

Next, we need to setup a service to run the Labrad manager. Note that we could do this manually by running the Labrad manager. For example, if we had extracted the scalabrad distro to `~/labrad`, we would just need to run `~/labrad/bin/labrad` to start the manager (with some arguments). However, it's more convenient to just set up a systemd service here.

3. To do this, copy `labrad_tools/systemd/labrad-manager.service` to `/etc/systemd/system`.

