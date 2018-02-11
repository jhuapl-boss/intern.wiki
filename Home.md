Currently, intern only works with the Boss data store when pip installed. However, we are currently working on expanding its capabilities to communicate with DVID and to be able to create a local storage system using HDF5. 

# **Overview**

The Integrated Toolkit for Extensible and Reproducible Neuroscience (`intern`) is a Python 2/3 module that enables big-data neuroscience. Currently, it provides an interface to the Boss API and Dvid API (through the RemoteExtension branch). Through the same branch, `intern` now allows the user to create a local HDF5 file in which smaller sized data could be temporarily stored offline for annotations in the same format as BOSS and Dvid data is stored for easy transfer from the created local storage to any of the others using `intern`'s remotes as explained in the examples tab.

In `intern`’s RemoteExtension branch, we have added DVID communication functionality. You can read more about Janelia’s DVID here: https://github.com/janelia-flyem/dvid. `intern` now allows you to communicate easily with BOSS and DVID to store data as you need it on either database, download it, annotate it and re-upload it to either of the storage databases. 

<img align="right" src=https://github.com/aplmicrons/intern/blob/master/Screen%20Shot%202018-02-10%20at%2011.27.32%20PM.png>

`intern` aims to move toward a universal data access toolbar large-scale neuroscience data. We have taken the first step by extending remote capability to Dvid and Boss data storages to enable scalable and sharable science.

It is important to note, that not all of the steps presented on the wiki are necessary to use intern to access DVID data. If you have the current API from which a DVID server is operating, you may already use the remote.

If you do not have access to a DVID server you can use Docker to run your own Dvid Instance.

BOSS examples:
To get started, begin with the intern
[Boss tutorials](https://github.com/jhuapl-boss/intern/wiki/Boss%20Tutorials).

Examples that focus on exercising the different API calls are
[here](https://github.com/jhuapl-boss/intern/wiki/Boss%20Examples).


