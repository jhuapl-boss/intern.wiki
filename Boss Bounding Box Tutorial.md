# Boss Bounding Boxes

## Introduction

The Boss provides a way to get two types of bounding boxes for a given id in
an annotation channel:

1. Loose bounding box: a bounding box that is cuboid aligned.  Because this bounding box is less precise, it is computed much faster.
2. Tight bounding box: a bounding box that exactly bounds the given id in the annotation channel.  It uses cutouts so it is slower to compute than a loose bounding box.

## Method Prototype

```python
    def get_bounding_box(self, resource, resolution, id, bb_type='loose'):
        """Get bounding box containing object specified by id.

        Currently only supports 'loose' bounding boxes.  The bounding box
        returned is cuboid aligned.

        Args:
            resource (intern.resource.Resource): Resource compatible with annotation operations.
            resolution (int): 0 indicates native resolution.
            id (int): Id of object of interest.
            bb_type (optional[string]): Defaults to 'loose'.

        Returns:
            (dict): {'x_range': [0, 10], 'y_range': [0, 10], 'z_range': [0, 10], 't_range': [0, 10]}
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

ann_chan = ChannelResource(
    ANN_CHAN_NAME , COLL_NAME, EXP_NAME, type='annotation', datatype='uint64')

resolution = 0
obj_id = 2221

# Get a loose bounding box for the given id.  An HTTPError will be raised if
# the id doesn't exist in the channel.
box = rmt.get_bounding_box(ann_chan, resolution, obj_id, 'loose')

# Get a tight bounding box for the given id.  An HTTPError will be raised if
# the id doesn't exist in the channel.
tight_box = rmt.get_bounding_box(ann_chan, resolution, obj_id, 'tight')
```
