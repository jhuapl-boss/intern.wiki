# Uploading Cutout Data

Before uploading cutout data, make sure you can answer yes to the following
questions.

Cutout checklist:
* Is the cutout within the dimensions of the experiment's coordinate frame?
* Does the data's type match the data type of the channel or layer?
* Is the `numpy` array arranged properly (Z-Y-X or time-Z-Y-X)?
* Are the coordinate offset given as numbers and not arrays? It is important to note that DVIDRemote will automatically create the space it needs to store the data regardless of its size. 

This tutorial explains how to create a collection, experiment, channel hierarchy and then use it to store a cutout of data. 

```python
import intern
from intern.remote.dvid import DVIDRemote

#Initializing Remote:
dvid = DVIDRemote({
	"protocol": "http",
	"host": "localhost:8000",
	})

#Creating Project, and chanel to store boxed data in
proj = dvid.create_project('Xbrain_Proj1','Data upload test')
print("This is your UUID:" + proj)
chan_setup = dvid.ChannelResource(CHAN_NAME/COLL_NAME/EXP_NAME, 'image', datatype='uint16')

X = 0
Y = 0
Z = 290

#Uploading data in specified channels and with given offest (X,Y,Z)
dataU = dvid.create_cutout(chan_setup,"xbrain_port9",X,Y,Z,"/*.tif")

```