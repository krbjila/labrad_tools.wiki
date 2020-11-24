The Registry server has a directory-like structure that holds dictionaries used by Labrad.

Our most common use case is adding new paths to the Registry, so available Labrad servers can be automatically detected on each node.

1. Start `ipython` and run the following:
```
import labrad
cxn = labrad.connect()
r = cxn.registry()
```
This should print out a list of available methods to run on the server. Note the directory-like structure (with commands like `cd()`, `dir()`, etc.). Running `r.dir()` should return a 2-tuple of arrays. The first element of the tuple is the list of available subdirectories. Each directory also has a dictionary-like structure, and the second element of the tuple displays the available dictionary keys.

2. Navigate to your node by running the following:
```
r.cd('Nodes')
r.cd('Name of your node')
r.dir()
```
`'Name of your node'` above should be the actual name of your node.