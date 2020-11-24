This is a quick guide to setting up a new Labrad node.

This assumes that you already have a Labrad manager running (see detailed instructions for [Windows](https://github.com/krbjila/labrad_tools/wiki/Setup-Manager-and--First-Node:-Windows-10) or [Ubuntu](https://github.com/krbjila/labrad_tools/wiki/Setup-Manager-and-First-Node:-Ubuntu)).

0. Make sure you're running Python 2 (at least for our current version of servers).

1. Install Labrad: `pip install pylabrad`

2. Set environment variables:
* LABRADHOST: This should be the IP address of the computer running the Manager.
* LABRADNODE: The name of your new node.
* LABRADPASSWORD: The Labrad password (which was set when starting up the Manager).
* LABRAD_TLS=off
On Windows, this can be done by searching "Edit system environment variables" and using the dialog that pops up. On Ubuntu, set the environment variables in `/etc/environment` (e.g., `LABRADNODE=mynode`), then log out and in to reload the environment variables.

3. Run `python -m labrad.node`.

4. You can check that the node is running properly using `ipython`. Run the following lines:
```
import labrad
cxn = labrad.connect()
cxn.servers
```
This should print out a list of running Labrad servers, including the name of your new node.

Finally, we can optionally add the path to the `labrad_tools` folder to the Registry, so Labrad can automatically detect the available servers. This also allows us to start and stop several servers at once using `labrad_tools/nodecontrol` (as opposed to starting the python script for each server manually).

5. [Adding a new path to the Registry](https://github.com/krbjila/labrad_tools/wiki/Adding-paths-to-the-registry).