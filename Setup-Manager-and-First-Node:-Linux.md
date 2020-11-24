This is a quick guide to setting up the Labrad manager and your first node.

Currently, the Labrad manager is setup and running on the main control computer ("bialkali"). In the unfortunate event that this computer dies, these instructions should be sufficient for getting Labrad running again. These instructions can also be used to setup an independent Labrad testbed for debugging new servers, etc.

1. Install pylabrad and anything other python packages you need: `pip install pylabrad`

2. Install the [Labrad manager](https://github.com/labrad/scalabrad). To do this, download the latest version of the binary distribution [here](https://bintray.com/labrad/generic/scalabrad#files) and extract somewhere (e.g., `~/labrad`). The manager needs Java to run, so install Java if needed: `sudo apt install openjdk-8-jdk`

Next, we need to setup a service to run the Labrad manager. We could just do this manually by running the Labrad manager binary. For example, if we had extracted the scalabrad distro to `~/labrad`, we would just need to run `~/labrad/bin/labrad` to start the manager (and passing in some arguments). However, it's more convenient to just set up a systemd service here so it runs automatically.

3. To do this, copy `labrad_tools/systemd/labrad-manager.service` to `/etc/systemd/system`. You'll probably need to edit the file before things work. Here is roughly what the file looks like:

```
[Unit]
Description=labrad manager
After=syslog.target

[Service]
Type=simple
User=username
Group=username
WorkingDirectory=/home/username/labrad_tools
ExecStart=/home/username/labrad/bin/labrad --tls-required=false --password=password
StandardOutput=syslog
StandardError=syslog

[Install]
WantedBy=multi-user.target
```

Above you'll want to set **username** and **password**
