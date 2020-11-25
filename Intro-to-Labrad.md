For more information see here:
* [LabRAD package](https://github.com/labrad)
* [Pylabrad wiki](https://github.com/labrad/pylabrad/wiki)
* [AMOLabRAD wiki maintained by Hartmut Haeffner, Wes Campbell, and Hidetoshi Katori groups](https://github.com/AMOLabRAD/AMOLabRAD/wiki)
* [Ye group Sr labrad_tools repos](https://github.com/yesrgang?tab=repositories)

This is intended to be a brief and intuitive introduction to how Labrad is used in our experiment control system.

Labrad (stylized "LabRAD", but we're lazy) is an ["asynchronous client/server RPC system designed for scientific laboratories"](https://github.com/labrad). Basically, it provides a protocol for different instruments on the experiment to talk to each other asynchronously. Much of the code that we interact with while running the experiment (GUI's, `sequencer`, `conductor`, etc.) is mainly independent from Labrad, except when we need to send information between independent pieces of code.