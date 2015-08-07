Butterfly can support multiple query schemes, which can be accessed directly via a web browser, or software clients like VAST.

### Default

The default query scheme is a standard url query string with the following required queries:

Structure: "servername:port/data/?datapath=**DATAPATH**&start=**x,y,z**&size=**dx,dy,dz**"  

- **DATAPATH** 
  - The complete path to the data on the physical server. You can add physical storage with data without restarting the server, and clients can simply provide the path upon request.
- **x,y,z** 
  - The starting coordinates of the volume being requested. Indexing begins at 0, and coordinates are comma-separated without spaces. 
- **dx,dy,dz**
  - The size of the volume requested. This is relative to the current zoom (mipmap) level in the xy plane. For example, size=512,512,10&mip=0 and size=256,256,10&mip=1 will return the same physical volume.

_Additional queries:_  
Queries are separated by '&', and are assigned their value by '='. The order does not matter. The following optional queries are supported:

- _&output=FORMAT_
  - Currently supported formats:
  - zip - binary zipped data
  - (png, jpg, jpeg, tiff, tif, bmp) - Single slice return. More formats can be configured in settings.py 
