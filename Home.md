## For Clients of the Server

- The [API for images and info is outlined here][0]
- Check this page again after 2017-03-15 for examples

## For Developers of the Server

- You'll first want to see [Keywords page](Keywords)
    - The Keyword Structures show which `NAMES` and `VALUES` all modules get and set.
- For a layout of the `AccessLayer` subclasses, check back by the end of March.
    - `API` This fully-featured handler can prepare `InfoQuery` and `DataQuery`. 
    - `OCP` This more standard handler will prepare `DataQuery` like the API.
- To get started check out the guides to each of the three `QueryLayer` subclasses
    - `InfoQuery` (This takes dictionary requests. It's ready for a `DataQuery`)
    - `DataQuery` ([This takes volume requests](DataQuery). It's ready for many `TileQuery`)
    - `TileQuery` (This takes small requests. It's ready for the `ImageLayer`)
- For a layout of the `ImageLayer` subclasses, check back by the end of March.
- For a layout of the `DatabaseLayer` subclasses, check back by 2017-03-15.
- For a layout of the `CoreLayer`, check back by the end of March.

[0]: https://github.com/microns-ariadne/ariadne-nda/blob/master/specs/finished.md#readme