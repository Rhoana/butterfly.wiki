# Creating new data formats

Here is an example of a minimal data format:

```python
from Datasource import Datasource

class TileSpecs(Datasource):
    """ Not implemented
    """
    @staticmethod
    def load_tile(t_query):
        """load a single tile (image)
        Arguments
        -----------
        t_query: :class:`TileQuery`
            With file path and image position
        Returns
        -----------
        np.ndarray
            An image array
        """

        # Get the offset for the tile
        i_z, i_y, i_x = t_query.index_zyx
        file_path = "{}/col={}_row={}.png".format(i_z, i_y, i_x)
        return cv2.imread(file_path,0)

    @staticmethod
    def preload_source(t_query):
        """load info from example tile (image)
        Arguments
        -----------
        t_query: :class:`TileQuery`
            Only the file path is needed
        Returns
        --------
        dict
            * data-type -- \
numpy datatype of any given tile
            * block-size -- \
numpy 3x1 array of any given tile shape
            * dimensions -- \
numpy 3x1 array of full volume shape
        """
        # Should be loaded from actual data
        FULL_SIZE = [3000, 25600, 25600]
        FILE_SIZE = [1, 1024, 1024]
        DATA_TYPE = 'uint8'

        # 'block-size', 'dimensions', and 'data-type'
        k_block = t_query.RUNTIME.IMAGE.BLOCK.NAME
        k_size = t_query.OUTPUT.INFO.SIZE.NAME
        k_type = t_query.OUTPUT.INFO.TYPE.NAME
        return dict(common, **{
            k_block: np.uint32([FILE_SIZE]),
            k_size: np.uint32(FULL_SIZE),
            k_type: DATA_TYPE,
        })
```