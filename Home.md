Welcome to the `pll-modules` wiki! You will find here more documentation material regarding `pll-modules`. Including, but not limited to, theoretical background, use cases, possible enhancements and a guide on how to contribute to `pll-modules`.

## Contributing to `pll-modules`

`pll-modules` follows the same rules as libpll. You can read about pll coding style here: [Contributing to libpll](https://github.com/xflouris/libpll/wiki/Contributing-to-libpll)

On top of that, a few rules apply to the modular structure.

1. Modules are independent. Apart from `algorithm`, there must be no dependencies between modules.
1. Whenever a function is updated, related documentation should be updated as well. If it affects test cases or examples, make sure they work properly before pushing. 
1. Please consider adding additional test cases, especially for critical functionality.

## Download and Install

1. Download the latest distribution at [Releases](https://github.com/ddarriba/pll-modules/releases)
1. Run ./configure && make && make install

## A Beginner's guide to `libpll`

## Modules
| Module    | Prefix       | Description             | API |
|-----------|--------------|-------------------------|-------------------------|
| [binary](../Binary-Module)    | pllmod_bin_  | Binary I/O | [API Reference](../API-Reference-(Binary-Module)) |
| [msa](../Msa-Module)       | pllmod_msa_  | MSA management | [API Reference](../API-Reference-(Msa-Module)) |
| [optimize](../Optimize-Module)  | pllmod_opt_  | Optimization algorithms | [API Reference](../API-Reference-(Optimize-Module)) |
| [tree](../Tree-Module)      | pllmod_tree_ | Tree management | [API Reference](../API-Reference-(Tree-Module)) |
| [util](../Util-Module)      | pllmod_util_ | Convenience functions | [API Reference](../API-Reference-(Util-Module)) |
| [algorithm](../Algorithm-Module) | pllmod_algo_ | High level algorithms | [API Reference](../API-Reference-(Algorithm-Module)) |
