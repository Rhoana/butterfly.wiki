## For Clients of the Server

- The [API for images and info is outlined here][0]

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


## For serving index.json files
Let's assume that:
- You have an image volume at `/n/TEST/2018_01_01/em.json`
- You have a segmented volume at `/n/TEST/2018_01_01/id.json`
  - This volume starts at `z=80` relative to the image volume

Before running `bfly`, save this file as `~/.rh-config.yaml`
```
bfly:
  log-level: WARNING
  db-type: Nodb
  experiments:
  - name: TEST
    samples:
    - name: '2018_01_01'
      datasets:
	  - name: '1x1y1z'
            channels:
            - name: 'em'
              path: /n/TEST/2018_01_01/em.json
            - name: 'id'
              offset: [80, 0, 0]
              path: /n/TEST/2018_01_01/id.json
```

[0]: https://github.com/microns-ariadne/ariadne-nda/blob/master/specs/finished.md#readme