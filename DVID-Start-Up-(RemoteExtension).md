## Introduction

Through the RemoteExtension branch, `intern` allows the user to spin-up a local DVID server using the DVIDRemote. This is specific to the DVIDRemote and there is no parallel function in the BossRemote due to the nature of each datastore.

## Method Prototype

```python
     def StartLocalDvid(self, repoName, portName, port, imagePath):
        """
        Method to spin up a local version of Dvid

        Args:
            repoName (str) : name of the repository docker container
            portName (str) : name of the port where dvid will be Running
            port (str) : Port where dvid will be Running
            imagePath(str) : name of the path where data is located

        Returns:
            Str : all outputs from the command prompt
        """
```

## Example

```python
import intern
from intern.remote.dvid import DVIDRemote

#Initialize DVID Remote
dvid = DVIDRemote({
	"protocol": "http",
	"host": "localhost:8000",
	})

#This path leads to where your data is stored.
path = "/Users/rod/to/where/your/data/is"

#Creating Local Dvid Repository
repo = dvid.StartLocalDvid("xbrain_dvid9","xbrain_port9","8000",path)
```
The example above, creates a local DVID repository on your `localhost:8000`. The path variable indicates the path to which the localDvid repository will be guided every time new data wants to be loaded. In this way, this file is the "Data-Loading" folder, any local data that needs to be uploaded to the  cloud-based datastore can be placed inside the "Data-Loading" folder prior to upload.