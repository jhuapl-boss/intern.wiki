# Boss Get Ids in Region

## Introduction

The Boss can return the non-zero ids defined in a given region of an annotation
channel.  If speed is important, use a cuboid-aligned region.

## Method Prototype

```python
    def get_ids_in_region(
            self, resource, resolution,
            x_range, y_range, z_range, time_range=[0, 1]):
        """Get all ids in the region defined by x_range, y_range, z_range.

        Args:
            resource (intern.resource.Resource): Resource compatible with annotation operations.
            resolution (int): 0 indicates native resolution.
            x_range (list[int]): x range such as [10, 20] which means x>=10 and x<20.
            y_range (list[int]): y range such as [10, 20] which means y>=10 and y<20.
            z_range (list[int]): z range such as [10, 20] which means z>=10 and z<20.
            time_range (optional [list[int]]): time range such as [30, 40] which means t>=30 and t<40.  Defaults to [0, 1].

        Returns:
            (list[int]): Example: [1, 2, 25].

        Raises:
            requests.HTTPError
            TypeError: if resource is not an annotation channel.
        """
```

## Example

```python
from intern.remote.boss import BossRemote
from intern.resource.boss.resource import *

rmt = BossRemote()

COLL_NAME = 'JHUAPL'
EXP_NAME = 'Mouse17'
ANN_CHAN_NAME = 'Algorithm1'

x_rng = [0, 8]
y_rng = [0, 4]
z_rng = [0, 5]

ann_chan = ChannelResource(
    ANN_CHAN_NAME , COLL_NAME, EXP_NAME, type='annotation', datatype='uint64')

resolution = 0

# A list of non-zero ids is returned.
ids = rmt.get_ids_in_region(ann_chan, resolution, x_rng, y_rng, z_rng)
```
