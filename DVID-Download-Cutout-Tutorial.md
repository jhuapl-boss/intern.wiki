# Downloading DVID Cutout:

Assuming data was uploaded as described in the [DVID Upload Data Tutorial](https://github.com/jhuapl-boss/intern/wiki/DVID-Upload-Cutout-Tutorial)], this tutorial shows how that data can be pulled down to a client.

```python
import intern
from intern.remote.dvid import DVIDRemote

#DVID Data fetch:
dvid = DVIDRemote({
	"protocol": "http",
	"host": "localhost:8000",
	})

#Your UUID = COLLECTION_NAME
chan = "COLLECTION_NAME/ChannelName"
volumeD = dvid.get_cutout(
	dvid.get_channel(chan),0
	[0,2560],[0,2560],[390,392]
	)
```