## Constructor Terms
```python
from QueryLayer import *
query = InfoQuery(**terms)
```
The `terms` are of a simple `dict` with at least:
```python
terms = {
    InfoQuery.INPUT.METHODS.NAME = __info__
}
'''
Where:
    __info__ in InfoQuery.INPUT.METHODS.INFO_LIST
'''
```
- For a list of all in INPUT.METHODS, see the [Keywords page](https://github.com/Rhoana/butterfly2/wiki/Keywords)