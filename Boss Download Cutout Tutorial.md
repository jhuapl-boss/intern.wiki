# Downloading Cutout Data

Assuming data was uploaded as described in the
[Boss Uploading Cutout Data](https://github.com/jhuapl-boss/intern/wiki/Boss Upload Cutout Tutorial)
tutorial, this tutorial shows how that data can be pulled down to a client.

```python
from intern.remote.boss import BossRemote
from intern.resource.boss.resource import *
import numpy

rmt = BossRemote()

COLL_NAME = 'JHUAPL'
EXP_NAME = 'Mouse17'
CHAN_NAME = 'EM2'

chan = ChannelResource(
    CHAN_NAME, COLL_NAME, EXP_NAME, 'image', datatype='uint16')

# Ranges use the Python convention where the second number is the stop
# value.  Thus, x_rng specifies x values where: 0 <= x < 8.
x_rng = [0, 8]
y_rng = [0, 4]
z_rng = [0, 5]

# Download the cutout from the channel.
data = rmt.get_cutout(chan, 0, x_rng, y_rng, z_rng)

# Alter the range to get a subsection of the original data.
sub_x = [2, 4]
sub_y = [2, 4]
sub_z = [2, 4]

sub_data = rmt.get_cutout(chan, 0, sub_x, sub_y, sub_z)
```
