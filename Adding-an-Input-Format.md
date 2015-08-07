To add a new type of data file system that you want to support, subclass `DataSource` and override its methods if necessary:

```python
from datasource import DataSource
import settings

class NewDataSource(DataSource):

    def __init__(self, core, datapath):
        super(NewDataSource, self).__init__(core, datapath)

    def index(self):
        super(NewDataSource, self).index()
        self.blocksize = (0, 0)

    def load(self, x, y, z, w, segmentation=False):
        cur_path = None
        return super(NewDataSource, self).load(cur_path, w, segmentation)

    def seg_to_color(self, slice):
        # super(NewDataSource, self).seg_to_color()
        return slice

    def get_boundaries(self):
        # super(NewDataSource, self).get_boundaries()
        pass
```

The purpose of the subclass is to be able to receive x,y,z tile coordinates in the `load()` method, and convert that into a filepath `cur_path`. 

For that purpose, these methods should: 
- `index()` - Find and construct appropriate indices and record filenames. 
- `load()` - Get `cur_path` using indices from `index()`.
  - If `segmentation=True`, then adjust path to that of ids. 
- `get_boundaries()` - Return full size of datasource to support the _fit_ query
- `seg_to_color()` - Optional method to convert ids to RGB using a color map.

See `_butterfly/mojo.py` for examples of all these methods.
