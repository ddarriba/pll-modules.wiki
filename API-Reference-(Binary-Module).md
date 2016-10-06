## Functions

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

## List of functions

### `pllmod_binary_create`<a name="bin_create"></a>

FILE * pllmod_binary_create(const char * filename,
                            pll_binary_header_t * header,
                            unsigned int access_type,
                            unsigned int n_blocks);


###`pllmod_binary_open`<a name="bin_open"></a>

```C
FILE * pllmod_binary_open(const char * filename,
                          pll_binary_header_t * header);
```
Open a binary file for reading.

Parameters:
 *  `filename` file to read from
 *  `header` file header

Returns pointer to the file


###`pllmod_binary_append_open`<a name="bin_append_open"></a>

```C
FILE * pllmod_binary_append_open(const char * filename,
                                 pll_binary_header_t * header);
```
Open file for appending

Parameters:
 * `filename` file to append to
 * `header` file header

Returns pointer to the file


###`pllmod_binary_close`<a name="bin_close"></a>

```C
int pllmod_binary_close(FILE * bin_file);
```
Close the binary file

Parameters:
* `bin_file` the file

Returns PLL_SUCESS if OK

###`pllmod_binary_get_map`<a name="bin_get_map"></a>

```C
pll_block_map_t * pllmod_binary_get_map(FILE * bin_file,
                                        unsigned int * n_blocks);
```

###`pllmod_binary_partition_dump`<a name="bin_partition_dump"></a>

```C
int pllmod_binary_partition_dump(FILE * bin_file,
                                 int block_id,
                                 pll_partition_t * partition,
                                 unsigned int attributes);
```
Save a partition to the binary file

Parameters:
* `bin_file` binary file
* `block_id` id of the block for random access, or local id
* `partition` the saved partition
* `attributes` the dumped attributes

Returns PLL_SUCCESS if OK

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
* `bin_file` binary file
* `block_id` id of the block for random access
* `partition` if NULL, creates a new partition
* `attributes` the loaded attributes
* `offset` offset to the data block, if known
  * `0`, if access is sequential
  * `PLLMOD_BIN_ACCESS_SEEK`, for searching in the file header

Returns pointer to the updated (or new) partition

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
* `bin_file` binary file
* `block_id` id of the block for random access, or local id
* `partition` the partition containing the saved CLV
* `clv_index` the index of the CLV
* `attributes` the dumped attributes

Returns PLL_SUCCESS if OK

###`pllmod_binary_clv_load`<a name="bin_clv_load"></a>

```C
int pllmod_binary_clv_load(FILE * bin_file,
                           int block_id,
                           pll_partition_t * partition,
                           unsigned int clv_index,
                           unsigned int * attributes,
                           long int offset);
```

###`pllmod_binary_utree_dump`<a name="bin_utree_dump"></a>

```C
int pllmod_binary_utree_dump(FILE * bin_file,
                             int block_id,
                             pll_utree_t * tree,
                             unsigned int tip_count,
                             unsigned int attributes);
```

###`pllmod_binary_utree_load`<a name="bin_utree_load"></a>

```C
pll_utree_t * pllmod_binary_utree_load(FILE * bin_file,
                                       int block_id,
                                       unsigned int * attributes,
                                       long int offset);
```

###`pllmod_binary_custom_dump`<a name="bin_custom_dump"></a>

```C
int pllmod_binary_custom_dump(FILE * bin_file,
                              int block_id,
                              void * data,
                              size_t size,
                              unsigned int attributes);
```

###`pllmod_binary_custom_load`<a name="bin_custom_load"></a>

```C
void * pllmod_binary_custom_load(FILE * bin_file,
                                 int block_id,
                                 size_t * size,
                                 unsigned int * type,
                                 unsigned int * attributes,
                                 long int offset);
```