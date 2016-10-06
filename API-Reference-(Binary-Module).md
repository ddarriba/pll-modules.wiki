## List of structures<a name="top"></a>

* [`pll_binary_header_t`](#bin_header)
* [`pll_block_map_t`](#block_map)
* [`pll_block_header_t`](#block_header)

## List of functions

* [`FILE * pllmod_binary_create`](#bin_create)
* [`FILE * pllmod_binary_open`](#bin_open)
* [`FILE * pllmod_binary_append_open`](#bin_append_open)
* [`int pllmod_binary_close`](#bin_close)
* [`pll_block_map_t * pllmod_binary_get_map`](#bin_get_map)
* [`int pllmod_binary_partition_dump`](#bin_partition_dump)
* [`pll_partition_t * pllmod_binary_partition_load`](#bin_partition_load)
* [`int pllmod_binary_clv_dump`](#bin_clv_dump)
* [`int pllmod_binary_clv_load`](#bin_clv_load)
* [`int pllmod_binary_utree_dump`](#bin_utree_dump)
* [`pll_utree_t * pllmod_binary_utree_load`](#bin_utree_load)
* [`int pllmod_binary_custom_dump`](#bin_custom_dump)
* [`void * pllmod_binary_custom_load`](#bin_custom_load)

## Structure descriptions

###`pll_binary_header_t`<a name="bin_header"></a>

```C
typedef struct
{
  unsigned int n_blocks;      //! number of blocks in the file
  unsigned int max_blocks;    //! maximum number of blocks (size of block map)
  unsigned int access_type;   //! PLLMOD_BIN_ACCESS_{SEQUENTIAL|RANDOM}
  char pad[4];                //! padding
  long map_offset;            //! offset of the block map
} pll_binary_header_t;
```

This is the main header of the binary stream. Access type can be sequential or random. If sequential, right after the header comes the first block, and we can jump from one block to the next one using `block_len`. If access is random, after the header comes a table with the offsets of the different blocks, such can we access directly.

[_index_](#top)

###`pll_block_map_t`<a name="block_map"></a>

```C
typedef struct
{
  long block_id;             //! user-defined block id
  long block_offset;         //! offset in the file
} pll_block_map_t;
```

Block map for random access

[_index_](#top)

###`pll_block_header_t`<a name="block_header"></a>

```C
typedef struct
{
  long block_id;             //! user-defined block id
  unsigned int type;         //! block type PLLMOD_BIN_BLOCK_...
  unsigned int attributes;   //! custom block attributes
  unsigned int alignment;    //! if memory should be aligned
  char pad[4];               //! padding
  size_t block_len;          //! block length
} pll_block_header_t;
```

Header stored before each block. If the binary file was created for random access, it may be important that attributes contain `PLLMOD_BIN_ATTRIB_UPDATE_MAP` such that the block map is updated. Otherwise the block will be only accessible sequentially after reading the previous block.

[_index_](#top)

## Function descriptions

### `pllmod_binary_create`<a name="bin_create"></a>

```C
FILE * pllmod_binary_create(const char * filename,
                            pll_binary_header_t * header,
                            unsigned int access_type,
                            unsigned int n_blocks);
```
Creates a new binary file for writing.

Parameters:
*  _filename:_ File to create
*  _header:_ Output parameter filled with the initial header information. In general users do not need to care about it anymore after calling this function.
*  _access_type:_ Should be either `PLLMOD_BIN_ACCESS_SEQUENTIAL` for sequential access file, or `PLLMOD_BIN_ACCESS_RANDOM` for random access file.
*  _n_blocks:_ If _access_type_ is PLL_BINARY_ACCESS_RANDOM, we need to know or estimate a (maximum) number of blocks that will be stored in the file such that the space for the map can be allocated.

Returns pointer to the file or `NULL` if an error occurs (check `pll_errno` and `pll_errmsg`).

[_index_](#top)

###`pllmod_binary_open`<a name="bin_open"></a>

```C
FILE * pllmod_binary_open(const char * filename,
                          pll_binary_header_t * header);
```
Open a binary file for reading.

Parameters:
 *  `filename` Binary file to read from.
 *  `header` File header (_output parameter_).

Returns pointer to the file, or `NULL` if an error occurs (check `pll_errno` and `pll_errmsg`).

[_index_](#top)

###`pllmod_binary_append_open`<a name="bin_append_open"></a>

```C
FILE * pllmod_binary_append_open(const char * filename,
                                 pll_binary_header_t * header);
```
Opens an already created binary file for appending.

Parameters:
 * _filename:_ File to append to.
 * _header:_ File header.

Returns pointer to the file or `NULL` if an error occurs (check `pll_errno` and `pll_errmsg`).

[_index_](#top)

###`pllmod_binary_close`<a name="bin_close"></a>

```C
int pllmod_binary_close(FILE * bin_file);
```
Close the binary file

Parameters:
* _bin_file:_ Binary file to close.

Returns `PLL_SUCCESS` if OK, or `PLL_FAILURE` if an error occurs (check `pll_errno` and `pll_errmsg`).

[_index_](#top)

###`pllmod_binary_get_map`<a name="bin_get_map"></a>

```C
pll_block_map_t * pllmod_binary_get_map(FILE * bin_file,
                                        unsigned int * n_blocks);
```

[_index_](#top)

###`pllmod_binary_partition_dump`<a name="bin_partition_dump"></a>

```C
int pllmod_binary_partition_dump(FILE * bin_file,
                                 int block_id,
                                 pll_partition_t * partition,
                                 unsigned int attributes);
```
Save a partition to the binary file

Parameters:
* _bin_file:_ Binary file.
* _block_id:_ Custom block identifier. It is also the index for finding the offset in the random access map. For instance, the client code can define block_id=1..10 for partitions, 11..20 for trees, etc. There are no constraints for sequential access files, but it must be unique for random access.
* _partition:_ The partition to save.
* _attributes:_ Custom attributes for the function. For random access, it should contain at least `PLL_BINARY_ATTRIB_UPDATE_MAP` such that the map is updated accordingly. Also, it can contain `PLLMOD_BIN_ATTRIB_PARTITION_DUMP_CLV` for storing the CLVs and `PLLMOD_BIN_ATTRIB_PARTITION_DUMP_WGT` for storing the pattern weights.

Returns PLL_SUCCESS if OK

[_index_](#top)

###`pllmod_binary_partition_load`<a name="bin_partition_load"></a>

```C
pll_partition_t * pllmod_binary_partition_load(FILE * bin_file,
                                               int block_id,
                                               pll_partition_t * partition,
                                               unsigned int * attributes,
                                               long int offset);
```
Load a partition from the binary file

Parameters:
* _bin_file:_ binary file.
* _block_id:_ Custom block identifier.
* _partition:_ if NULL, creates a new partition.
* _attributes:_ the loaded attributes.
* _offset:_ offset to the data block, if known.
  * `0`, if access is sequential.
  * `PLLMOD_BIN_ACCESS_SEEK`, for searching in the file header.

Returns pointer to the updated (or new) partition, or `NULL` if an error occurs (check `pll_errno` and `pll_errmsg`).

[_index_](#top)

###`pllmod_binary_clv_dump`<a name="bin_clv_dump"></a>

```C
int pllmod_binary_clv_dump(FILE * bin_file,
                           int block_id,
                           pll_partition_t * partition,
                           unsigned int clv_index,
                           unsigned int attributes);
```

Save a partition to the binary file

Parameters:
* _bin_file:_ binary file.
* _block_id:_ Custom block identifier. It is also the index for finding the offset in the random access map. For instance, the client code can define block_id=1..10 for partitions, 11..20 for trees, etc. There are no constraints for sequential access files, but it must be unique for random access.
* _partition:_ the partition containing the saved CLV.
* _clv_index:_ the index of the CLV.
* _attributes:_ Custom attributes for the function. For random access, it should contain at least `PLL_BINARY_ATTRIB_UPDATE_MAP` such that the map is updated accordingly.

Returns `PLL_SUCCESS` if OK, or `PLL_FAILURE` if an error occurs (check `pll_errno` and `pll_errmsg`).

[_index_](#top)

###`pllmod_binary_clv_load`<a name="bin_clv_load"></a>

```C
int pllmod_binary_clv_load(FILE * bin_file,
                           int block_id,
                           pll_partition_t * partition,
                           unsigned int clv_index,
                           unsigned int * attributes,
                           long int offset);
```

[_index_](#top)

###`pllmod_binary_utree_dump`<a name="bin_utree_dump"></a>

```C
int pllmod_binary_utree_dump(FILE * bin_file,
                             int block_id,
                             pll_utree_t * tree,
                             unsigned int tip_count,
                             unsigned int attributes);
```

[_index_](#top)

###`pllmod_binary_utree_load`<a name="bin_utree_load"></a>

```C
pll_utree_t * pllmod_binary_utree_load(FILE * bin_file,
                                       int block_id,
                                       unsigned int * attributes,
                                       long int offset);
```

[_index_](#top)

###`pllmod_binary_custom_dump`<a name="bin_custom_dump"></a>

```C
int pllmod_binary_custom_dump(FILE * bin_file,
                              int block_id,
                              void * data,
                              size_t size,
                              unsigned int attributes);
```

Parameters:
* _bin_file:_ The file pointer returned by the previous function.
* _block_id:_ Custom block identifier. It is also the index for finding the offset in the random access map. For instance, the client code can define block_id=1..10 for partitions, 11..20 for trees, etc. There are no constraints for sequential access files, but it must be unique for random access. There are no constraints for sequential access files, but it must be unique for random access.
* _data:_ The memory block to be saved.
* _size:_ The size of _data_.
* _attributes:_ Custom attributes for the function. For random access, it should contain at least `PLL_BINARY_ATTRIB_UPDATE_MAP` such that the map is updated accordingly.

Returns `PLL_SUCCESS` if OK, or `PLL_FAILURE` if the block could not be dumped (check `pll_errno` and `pll_errmsg`).

[_index_](#top)

###`pllmod_binary_custom_load`<a name="bin_custom_load"></a>

```C
void * pllmod_binary_custom_load(FILE * bin_file,
                                 int block_id,
                                 size_t * size,
                                 unsigned int * type,
                                 unsigned int * attributes,
                                 long int offset);
```

[_index_](#top)