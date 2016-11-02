# Working with Project Metadata

Metadata is stored as key-value pairs.  intern uses Python dictionaries
to specify these key-value pairs.

This tutorial assumes the data hierarchy demonstrated in the
[Boss Project Auth](https://github.com/jhuapl-boss/intern/wiki/Boss Project Auth Tutorial)
tutorial, exists.

First, begin with the standard import statements and an instance of the
`BossRemote` class.

```python
from intern.remote.boss import BossRemote
from intern.resource.boss.resource import *

rmt = BossRemote()
```
Since we already created these resources, we can instantiate the
corresponding resource classes with the bare minimum arguments.  The
bare minimum is the resource's name and the names of any parents.  In the case
of channels, the `type` of the channel must also be provided.

```python
collection = CollectionResource('JHUAPL')
experiment = ExperimentResource('Mouse17', 'JHUAPL', coord_frame='JHUAPLFrame')
channel = ChannelResource('EM', 'JHUAPL', 'Mouse17', 'image')
layer = ChannelResource(
    'Algorithm1', 'JHUAPL', 'Mouse17', 'annotation')
```

Add initial metadata using `create_metadata()`.

```python
coll_data = {'poc': 'Jane Doe'}
rmt.create_metadata(collection, coll_data)

exp_data = {'weight': '20g', 'diet': 'C2', 'date': '23-May-2016'}
rmt.create_metadata(experiment, exp_data)

chan_data = {'channel_prep': '342', 'microscope': 'sem4'}
rmt.create_metadata(channel, chan_data)

layer_data = {'confidence': '57', 'date': '27-May-2016', 'tolerance': '4'}
rmt.create_metadata(layer, layer_data)
```

`list_metadata()` gets the keys associated with a resource.  The keys are
returned as a list.

```python
layer_keys = rmt.list_metadata(layer)
print(layer_keys)
```

Use `get_metadata()` to retrieve existing key-value pairs.  This method
takes a list of keys, so multiple key-value pairs may be retrieved with
a single call.

```python
layer_kvals = rmt.get_metadata(layer, ['confidence', 'tolerance'])
print(layer_kvals)
```

To get all key-value pairs associated with a resource, the output of
`list_metadata()` can be passed to `get_metadata()`.

```python
all_layer_kvals = rmt.get_metadata(layer, rmt.list_metadata(layer))
print(all_layer_kvals)
```

Change the values of existing keys using `update_metadata()`.  This method
takes a Python dictionary just like `create_metadata()`.  Let's change the
values stored for the channel.

```python
chan_new_data = {'channel_prep': '345', 'microscope': 'sem3'}
rmt.update_metadata(channel, chan_new_data)
```

Finally, let's remove the POC information associated with the collection using
`delete_metadata()`.  Like `get_metadata()`, this method takes a list of
keys.  In this case, we'll provide a list with just one element.

```python
rmt.delete_metadata(collection, ['poc'])
```
