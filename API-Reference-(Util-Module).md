## List of structures<a name="top"></a>

* [`pllmod_subst_model_t`](#subst_model)
* [`pllmod_mixture_model_t`](#mixture_model)

## List of flags
| Flag | Description |
|-----------------------------|-------------------|
| _PLLMOD_UTIL_MIXTYPE_FIXED_ |  |
| _PLLMOD_UTIL_MIXTYPE_GAMMA_ | Mixture model linked to Gamma rate categories |
| _PLLMOD_UTIL_MIXTYPE_FREE_  | Mixture model with free rates |

## List of functions

* [`unsigned int pllmod_util_subst_rate_count`](#util_)
* [`double * pllmod_util_get_equal_freqs`](#util_)
* [`double * pllmod_util_get_equal_rates`](#util_)
* [`pllmod_subst_model_t * pllmod_util_model_create_custom`](#util_model_)
* [`void pllmod_util_model_destroy`](#util_model_)
* [`pllmod_subst_model_t * pllmod_util_model_clone`](#util_model_)
* [`int * pllmod_util_model_string_to_sym`](#util_model_)
* [`pllmod_mixture_model_t * pllmod_util_model_mixture_create`](#util_model_)
* [`void pllmod_util_model_mixture_destroy`](#util_model_)
* [`pllmod_mixture_model_t * pllmod_util_model_mixture_clone`](#util_model_)
* [`unsigned int pllmod_util_model_count_dna`](#util_model_)
* [`char ** pllmod_util_model_names_dna`](#util_model_)
* [`int pllmod_util_model_exists_dna`](#util_model_)
* [`pllmod_subst_model_t * pllmod_util_model_info_dna`](#util_model_)
* [`unsigned int pllmod_util_model_count_protein`](#util_model_)
* [`char ** pllmod_util_model_names_protein`](#util_model_)
* [`int pllmod_util_model_exists_protein`](#util_model_)
* [`pllmod_subst_model_t * pllmod_util_model_info_protein`](#util_model_)
* [`int pllmod_util_model_set_protein`](#util_model_)
* [`int pllmod_util_model_exists_protmix`](#util_model_)
* [`pllmod_mixture_model_t * pllmod_util_model_info_protmix`](#util_model_)
* [`int pllmod_util_model_set_protmix`](#util_model_)
* [`unsigned int pllmod_util_model_count_genotype`](#util_model_)
* [`char ** pllmod_util_model_names_genotype`](#util_model_)
* [`int pllmod_util_model_exists_genotype`](#util_model_)
* [`pllmod_subst_model_t * pllmod_util_model_info_genotype`](#util_model_)

* [`double pllmod_algo_spr_round`](#algo_opt_spr_round)

## Structure descriptions

[_index_](#top)

## Function descriptions

[_index_](#top)