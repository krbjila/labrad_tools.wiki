This is a quick guide to setting up the Labrad manager and your first node on Windows.

Currently, the Labrad manager is setup and running on the main control computer ("bialkali"). In the unfortunate event that this computer dies, these instructions should be sufficient for getting Labrad running again, using a Windows machine as the main control computer. These instructions can also be used to setup an independent Labrad testbed for debugging new servers, etc.

0. Make sure you're using Python 2!

1. Install pylabrad and anything other python packages you need: `pip install pylabrad`

2. Install the [Labrad manager](https://github.com/labrad/scalabrad). To do this, download the latest version of the binary distribution [here](https://bintray.com/labrad/generic/scalabrad#files) and extract somewhere (e.g., `C:\Users\username\Desktop\labrad`).

3. Next, we need to configure a few environment variables. To do this, find "Edit system environment variables". Set the following environment variables:
```
LABRADHOST=localhost
LABRADPASSWORD=your_labrad_password
LABRADNODE=name_of_your_node
LABRAD_TLS=off
```

4. Run the Labrad manager (wherever you extracted the scalabrad distribution, plus `\bin\labrad.bat`).

5. Now, we should be able to check that Labrad is at least running correctly. Run `ipython` and then try the following:
```
import labrad
cxn = labrad.connect()
cxn.servers
```
This should print a list of running servers (e.g., auth, manager, registry). If there are no errors, then you are good to go!

6. Start your node. This is easy! Just do `python -m labrad.node`. To check if it worked, follow the directions in (6) again. You should see a new server appear in the list, with the name of the `LABRADNODE` environment variable (for example, if you set `LABRADNODE=test`, you should see a new server `node_test`). You can now start servers on your new node.