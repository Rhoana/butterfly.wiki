Three keyword structures `from UtilityLayer import *` help butterfly layers share the same keywords when modifying `INPUT` requests, loading tiles at `RUNTIME` and serving text `OUTPUT`. 

### Writing Request Parsers and Queries

The `RequestParser.py` and `Query.py` subclasses have each have their own set of these `INPUT`,`RUNTIME`, and `OUTPUT` structures. You'll get and set them in a `DataQuery` like this: 
```python
from QueryLayer import *
query = DataQuery(**terms)
dtype = query.OUTPUT.INFO.TYPE
img = query.INPUT.IMAGE

# For printing in a single line such as any of the four examples in block quote below
def show(c):
    print c, img.VIEW.NAME,'the', dtype.VALUE, img.FORMAT.VALUE, 'with', img.VIEW.VALUE

# A FORMAT.VALUE that needs color uses COLOR.NAME to view TYPE.VALUE of large IDs
if img.FORMAT.VALUE in img.FORMAT.COLOR_LIST and dtype.VALUE in dtype.ID_LIST:
    img.VIEW.VALUE = img.VIEW.COLOR.NAME
    show('Changed:')
else:
    show('')

'''
view the uint8 png with grayscale
view the uint32 tif with grayscale
Changed: view the uint16 jpg with colormap
Changed: view the uint32 png with colormap
'''
```
- For the needed `terms` for `DataQuery`, please see [the DataQuery page](DataQuery)
- You can always get static `NAME` and `LIST` keywords from `DataQuery`
    - You should only set or get `VALUE` keywords from `query = DataQuery(**terms)`
    - The `VALUE` keywords from `DataQuery` will always be a global default `VALUE`
- `InfoQuery` and `TileQuery` work in much the same way

## All Keyword Structures
- Here are all three keywords structures with all default `VALUE`:
```
INPUT:                                 | RUNTIME:                               | OUTPUT:                               
  FEATURES:                            |   CACHE:                               |   INFO:                               
    BOOL_LIST:                         |     LIST:                              |     CHANNEL:                          
    - is_synapse                       |     - max-cache-size                   |       NAME: name                      
    - is_neuron                        |     - meta-size                        |     LIST:                             
    LABEL_LIST:                        |     MAX:                               |     - path                            
    - synapse_ids                      |       NAME: max-cache-size             |     - data-type                       
    - neuron_ids                       |       VALUE: 1073741824                |     - list                            
    LINK_LIST:                         |     META:                              |     - name                            
    - synapse_parent                   |       NAME: meta-size                  |     - dimensions                      
    - neuron_children                  |       VALUE: 567                       |     NAMES:                            
    LIST:                              |   DB:                                  |       NAME: list                      
    - neuron_children                  |     FILE:                              |     PATH:                             
    - synapse_ids                      |       LIST:                            |       NAME: path                      
    - neuron_ids                       |       - synapse-connections.json       |     SIZE:                             
    - neuron_keypoint                  |       SYNAPSE:                         |       LIST:                           
    - is_neuron                        |         LIST:                          |       - y                             
    - voxel_list                       |         - neuron_1                     |       - x                             
    - synapse_keypoint                 |         - neuron_2                     |       - z                             
    - synapse_parent                   |         - synapse_center               |       NAME: dimensions                
    - is_synapse                       |         NAME: synapse-connections.json |       X:                              
    NAME: feature                      |         NEURON_LIST:                   |         NAME: x                       
    NEURON_CHILDREN:                   |         - neuron_1                     |       Y:                              
      NAME: neuron_children            |         - neuron_2                     |         NAME: y                       
    NEURON_LIST:                       |         POINT:                         |       Z:                              
    - neuron_keypoint                  |           LIST:                        |         NAME: z                       
    - neuron_ids                       |           - z                          |     TYPE:                             
    - is_neuron                        |           - y                          |       ID_LIST:                        
    POINT_LIST:                        |           - x                          |       - uint16                        
    - synapse_keypoint                 |           NAME: synapse_center         |       - uint32                        
    - neuron_keypoint                  |     JOIN:                              |       LIST:                           
    SYNAPSE_LINKS:                     |       NAME: '{}://{}'                  |       - uint16                        
      NAME: synapse_parent             |     LIST:                              |       - uint32                        
    SYNAPSE_LIST:                      |     - '{}://{}'                        |       - uint8                         
    - synapse_keypoint                 |     TABLE:                             |       - float32                       
    - neuron_children                  |       ALL:                             |       NAME: data-type                 
    - synapse_parent                   |         LIST:                          |       RAW_LIST:                       
    - synapse_ids                      |         - z                            |       - uint8                         
    - is_synapse                       |         - y                            |       - float32                       
    VOXEL_LIST:                        |         - x                            |       VALUE: uint8                    
    - voxel_list                       |         POINT_LIST:                    |                                       
  GROUP:                               |         - z                            |                                       
    LIST:                              |         - y                            |                                       
    - experiment                       |         - x                            |                                       
    - sample                           |       LIST:                            |                                       
    - dataset                          |       - neuron                         |                                       
    - channel                          |       - synapse                        |                                       
    NAME: name                         |       NEURON:                          |                                       
  IMAGE:                               |         KEY:                           |                                       
    FORMAT:                            |           NAME: neuron                 |                                       
      COLOR_LIST:                      |         KEY_LIST:                      |                                       
      - png                            |         - neuron                       |                                       
      - jpg                            |         LIST:                          |                                       
      - bmp                            |         - neuron                       |                                       
      LIST:                            |         NAME: neuron                   |                                       
      - zip                            |       SYNAPSE:                         |                                       
      - png                            |         KEY:                           |                                       
      - jpg                            |           NAME: __id                   |                                       
      - bmp                            |         KEY_LIST:                      |                                       
      - tif                            |         - n1                           |                                       
      - tiff                           |         - n2                           |                                       
      NAME: format                     |         LIST:                          |                                       
      TIF_LIST:                        |         - n1                           |                                       
      - tif                            |         - n2                           |                                       
      - tiff                           |         - __id                         |                                       
      VALUE: png                       |         NAME: synapse                  |                                       
      ZIP_LIST:                        |         NEURON_LIST:                   |                                       
      - zip                            |         - n1                           |                                       
    LIST:                              |         - n2                           |                                       
    - view                             |   ERROR:                               |                                       
    - format                           |     CHECK:                             |                                       
    VIEW:                              |       NAME: check                      |                                       
      COLOR:                           |     LIST:                              |                                       
        NAME: colormap                 |     - term                             |                                       
      GRAY:                            |     - check                            |                                       
        NAME: grayscale                |     - value                            |                                       
      LIST:                            |     OUT:                               |                                       
      - colormap                       |       NAME: value                      |                                       
      - grayscale                      |     TERM:                              |                                       
      - rgb                            |       NAME: term                       |                                       
      NAME: view                       |   IMAGE:                               |                                       
      RGB:                             |     BLOCK:                             |                                       
        NAME: rgb                      |       LIST:                            |                                       
      VALUE: grayscale                 |       - 1                              |                                       
  INFO:                                |       - 512                            |                                       
    FORMAT:                            |       NAME: block-size                 |                                       
      LIST:                            |       VALUE:                           |                                       
      - json                           |       - 1                              |                                       
      - yaml                           |       - 512                            |                                       
      NAME: format                     |       - 512                            |                                       
      VALUE: json                      |     LIST:                              |                                       
    ID:                                |     - source-type                      |                                       
      NAME: id                         |     - block-size                       |                                       
    LIST:                              |     SOURCE:                            |                                       
    - id                               |       HDF5:                            |                                       
    - format                           |         INNER:                         |                                       
  METHODS:                             |           NAME: dataset-path           |                                       
    FEAT:                              |           VALUE: main                  |                                       
      NAME: entity_feature             |         LIST:                          |                                       
    GROUP_LIST:                        |         - filename                     |                                       
    - experiments                      |         - dataset-path                 |                                       
    - samples                          |         NAME: hdf5                     |                                       
    - datasets                         |         OUTER:                         |                                       
    - channels                         |           NAME: filename               |                                       
    IMAGE_LIST:                        |       LIST:                            |                                       
    - data                             |       - hdf5                           |                                       
    - mask                             |       - tilespecs                      |                                       
    INFO_LIST:                         |       - mojo                           |                                       
    - channel_metadata                 |       - regularimagestack              |                                       
    - entity_feature                   |       NAME: source-type                |                                       
    LIST:                              |       VALUE: regularimagestack         |                                       
    - entity_feature                   |   TILE:                                |                                       
    - channel_metadata                 |     KJI:                               |                                       
    - data                             |       NAME: kji                        |                                       
    - mask                             |     LIST:                              |                                       
    - experiments                      |     - kji                              |                                       
    - samples                          |     - zyx                              |                                       
    - datasets                         |     - scales                           |                                       
    - channels                         |     SCALES:                            |                                       
    META:                              |       NAME: scales                     |                                       
      NAME: channel_metadata           |     ZYX:                               |                                       
    NAME: method                       |       NAME: zyx                        |                                       
  POSITION:                            |                                        |                                       
    DEPTH:                             |                                        |                                       
      NAME: depth                      |                                        |                                       
      VALUE: 1                         |                                        |                                       
    HEIGHT:                            |                                        |                                       
      NAME: height                     |                                        |                                       
    LIST:                              |                                        |                                       
    - height                           |                                        |                                       
    - width                            |                                        |                                       
    - depth                            |                                        |                                       
    - y                                |                                        |                                       
    - x                                |                                        |                                       
    - z                                |                                        |                                       
    WIDTH:                             |                                        |                                       
      NAME: width                      |                                        |                                       
    X:                                 |                                        |                                       
      NAME: x                          |                                        |                                       
    Y:                                 |                                        |                                       
      NAME: y                          |                                        |                                       
    Z:                                 |                                        |                                       
      NAME: z                          |                                        |                                       
  RESOLUTION:                          |                                        |                                       
    LIST:                              |                                        |                                       
    - y-res                            |                                        |                                       
    - x-res                            |                                        |                                       
    - z-res                            |                                        |                                       
    - resolution                       |                                        |                                       
    X:                                 |                                        |                                       
      NAME: x-res                      |                                        |                                       
    XY:                                |                                        |                                       
      NAME: resolution                 |                                        |                                       
      VALUE: 0                         |                                        |                                       
    Y:                                 |                                        |                                       
      NAME: y-res                      |                                        |                                       
    Z:                                 |                                        |                                       
      NAME: z-res                      |                                        |                                       
                                       |                                        |                                       
```        
## NOTES
**On x, y, and z**
- The `NAMES` of `x`, `y`, and `z` are overloaded
    - In `INPUT.POSITION`, they define the origin of the full request in source voxels.
    - In `RUNTIME.TILE.OUTSIDE`, they count `block-size` offsets of a tile from the origin.
    - In `OUTPUT.SIZE`, they give the full-size source dimensions in source voxels.

**On block-size and resolution**
- The `block-size` defines the maximum output voxels for a given tile.
    - For all in `RUNTIME.SOURCE` except `mojo`, block size is arbitrary
         - The `block-size` for all but `mojo` is the shape of one image or slice.
- **The concept of `resolution`, scale, or zoom-level takes two forms here.**
    - `INPUT.RESOLUTION.XY` should apply to x and y, but not to z
        - Other members of `INPUT.RESOLUTION` overrule `INPUT.RESOLUTION.XY`
        - These give a number of times to halve the image resolution along an axis.
    - `RUNTIME.TILE` has `SCALES` such that:
        - `RUNTIME.TILE.SCALES.VALUE == map(lambda r: 2**getattr(INPUT.RESOLUTION,r).VALUE,'ZYX')`
        - Or, in pseudocode `RUNTIME.TILE.SCALES = 2**INPUT.RESOLUTION`
