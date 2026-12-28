# Changelog

2026-12-28 

  - version `0.2` released

2026-12-25

  - a lot of fixes from https://github.com/michal-h21/lua-uca/pull/8 
    thanks to Udi Fogiel: 
    - conforms to the Unicode Collation Algorithm (UTS #10) and uses CLDR's
      root collation (Unicode 18.0.0), with many fixes; the `lua-uca-ducet`
      module is renamed `lua-uca-root` (the old name still works).
    - normalize to NFD by default when `lua-uni-normalize` is available (in LuaTeX).
    - unknown script names and scripts listed twice in `reorder` are errors.
    - added the collation rules of all CLDR locales: the `locale` option
      (BCP 47 tags, with `-u-` keys) and `[import]`.
    - added CLDR's full tailoring rule syntax.
    - added the options `variable_weighting`, `max_variable`, `strength`,
      `case_first`, `case_level`, `numeric`, `identical_level`, `han_order`,
      and the `set` method.
    - added the conformance tests.
    

2025-03-31

  - fixed `de_din2` sorting rules (thanks to Herbert Voss).

2024-05-09

  - version `0.1d` released.

2024-05-07

  - fixed French support (thanks to Daniel Flipo).
 

2024-05-04

  - fixed Chinese support (thanks to Zeping Lee).
  - version `0.1c` released.

2022-03-08

  - working on better French support (thanks to Daniel Flipo).
  - don't use NFC normalization.
  - added `accents_backward` option.


2021-11-10

  - version `0.1b` released.

2021-11-09

  - cache string to codepoint conversion.
  - use NFC normalization with LuaTeX.

2021-09-16

  - version `0.1a` released.
  - added sorting rules for all languages contained in CLDR collation files.

2020-06-09

  - moved development information that depends on files not distributed on CTAN to `HACKING.md`. 
  - extended documentation.

2020-03-24
  
  - version `0.1` released.
  - initial version for CTAN.
