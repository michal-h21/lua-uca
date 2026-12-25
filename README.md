\iffalse
# The `Lua-UCA` package
\fi

This package adds support for the [Unicode collation algorithm](https://unicode.org/reports/tr10/) for Lua 5.3 and later. 
It is mainly intended for use with Lua\TeX and working \TeX\ distribution, but it can work also as a standalone
Lua module. You will need to install a required [Lua-uni-algos](https://github.com/latex3/lua-uni-algos) package by hand
in that case.

The root collation order is CLDR's, the base of the language rules: the order
of the Unicode Collation Algorithm (UCA) version 18.0.0, in which only spaces
and punctuation are variable characters. The `lua-uca-root` module contains
it; the older name `lua-uca-ducet` gives the same table.


## Usage

To sort a table using Czech collation rules:

   
    kpse.set_program_name "luatex"
    local root = require "lua-uca.lua-uca-root"
    local collator = require "lua-uca.lua-uca-collator"
    local languages = require "lua-uca.lua-uca-languages"
    
    local collator_obj = collator.new(root)
    -- load Czech rules
    collator_obj = languages.cs(collator_obj)
    
    local t = {"cihla",  "chochol", "hudba", "jasan", "čáp"}
    
    table.sort(t, function(a,b) 
      return collator_obj:compare_strings(a,b) 
    end)
    
    for _, v in ipairs(t) do
      print(v)
    end

The output:

> cihla
> čáp
> hudba
> chochol
> jasan

### Locales

The `locale` option gives a collator the rules of a locale from the Unicode
Common Locale Data Repository (CLDR), as in ICU. The locale is a BCP 47
language tag:

    local collator_obj = collator.new(root, {locale = "cs"})

A locale without rules of its own uses those of its parent (`de-CH` those of
`de`), and the root collation is that of the locales that need no rules
(`en`, `pt`). `zh-TW` is `zh-Hant`. Some locales
have several collation types, selected with `-u-co-`: `de-u-co-phonebk`
(German phone books, ä as ae), `es-u-co-trad` (traditional Spanish), `zh`
(pinyin, the default), `zh-u-co-stroke`, `zh-u-co-zhuyin`. The other `-u-`
keys set options: `-u-kn` sorts numbers by their value, `-u-ka-shifted`
ignores spaces and punctuation, `-u-kf-upper` sorts uppercase first, `-u-kr-`
reorders scripts, as in `-u-kr-grek-latn`. Options given with `locale` come
after them:

    collator.new(root, {locale = "en-u-kn", strength = 2})

The `locale` option can only be given to `collator.new`.

The `lua-uca-languages` module of the example above remains for older
documents. Its rules are written by hand from an older CLDR version, and some
of them are not CLDR's.

More samples of the library usage can be found in the source repository of this package on [Github](https://github.com/michal-h21/lua-uca).
% See `HACKING.md` file in the repo for more information.

## Use with Xindex processor

[Xindex](https://www.ctan.org/pkg/xindex) is flexible index processor written
in Lua by Herbert Voß. It has built-in `Lua-UCA` support starting with version
`0.23`. The support can be requested using the `-u` option:

     xindex -u -l no -c norsk filename.idx

## Use with LuaJIT

The default version of `lua-uca-root` fails with Luajit. You can use alternative version of this file, `lua-uca-root-jit` (or `lua-uca-ducet-jit`). The
[lua-utf8](https://github.com/starwing/luautf8) library is needed. The
`lua-uni-normalize` library does not work with LuaJIT, so strings are not
normalized.

## Use with OpTeX
See [OpTeX trick 187](https://petr.olsak.net/optex/optex-tricks.html#ucasort) for instructions
on how to use `lua-uca` to sort the index, bibliography and more in OpTeX.

## Change sorting rules

The simplest way to change the default sorting order is to use the
`tailor_string` method of the `collator_obj` object. It updates the collator object using
the rule syntax of the [Unicode locale data
markup
language](https://www.unicode.org/reports/tr35/tr35-collation.html#Orderings),
as in ICU: resets with `[before n]` and logical positions such as
`[first variable]`, `*` lists, contexts (`|`) and expansions (`/`), and the
settings `[strength n]`, `[alternate shifted]`, `[maxVariable punct]`,
`[caseFirst upper]`, `[caseLevel on]`, `[backwards 2]`, `[normalization on]`,
`[numericOrdering on]` and `[reorder Grek Latn]`.
`[import cs]` adds the rules of a locale (with a type: `[import de-u-co-phonebk]`).

    collator_obj:tailor_string "&a<b"

Full example with Czech rules:

    kpse.set_program_name "luatex"
    local root = require "lua-uca.lua-uca-root"
    local collator = require "lua-uca.lua-uca-collator"
    local languages = require "lua-uca.lua-uca-languages"
    
    local collator_obj = collator.new(root)
    local tailoring = function(s) collator_obj:tailor_string(s) end

    tailoring "&c<č<<<Č"
    tailoring "&h<ch<<<cH<<<Ch<<<CH"
    tailoring "&R<ř<<<Ř"
    tailoring "&s<š<<<Š"
    tailoring "&z<ž<<<Ž"

Note that the sequence of letters `ch`, `Ch`, `cH` and `CH` will be sorted after `h`

It is also possible to expand a letter to multiple letters, like this example for DIN 2:


    tailoring "&Ö=Oe"
    tailoring "&ö=oe"

Some languages, like Norwegian, sort uppercase letters before lowercase. This
can be enabled using `collator_obj:uppercase_first()` function (the same as
the `case_first` option set to `"upper"`, see below):

    local tailoring = function(s) collator_obj:tailor_string(s) end
    collator_obj:uppercase_first()
    tailoring("&D<<đ<<<Đ<<ð<<<Ð")
    tailoring("&th<<<þ")
    tailoring("&TH<<<Þ")
    tailoring("&Y<<ü<<<Ü<<ű<<<Ű")
    tailoring("&ǀ<æ<<<Æ<<ä<<<Ä<ø<<<Ø<<ö<<<Ö<<ő<<<Ő<å<<<Å<<<aa<<<Aa<<<AA")
    tailoring("&oe<<œ<<<Œ")


### Options

Options can be given when the collator is created, changed later with the
`set` method, or set as fields of the collator object:

    local collator_obj = collator.new(root, {variable_weighting = "shifted"})
    collator_obj:set {identical_level = true}
    collator_obj.accents_backward = true

Some languages, for example Canadian French, sort accent backwards, like
gêne < gëne < gêné. In this case, set the `accents_backward` option to
`true`.

Spaces and punctuation are variable characters. By default, they are sorted
as the other characters (`"non-ignorable"`). Set the `variable_weighting`
option to `"shifted"` to ignore them, unless the strings are otherwise equal,
so that "de luge", "de-luge" and "deluge" sort together, or to `"blanked"`
to ignore them completely.

The `max_variable` option selects the variable characters: `"space"`,
`"punct"` (spaces and punctuation, the default), `"symbol"` (also symbols),
`"currency"` (also currency signs), or `"ducet"` (those of the Default
Unicode Collation Element Table, almost all symbols).

The `case_first` option sorts uppercase first (`"upper"`) or lowercase first
(`"lower"`), before the other tertiary differences, such as those of
fullwidth forms; large Kana count as uppercase, small ones as lowercase.
Without it (`"off"`, the default), case is one of the tertiary differences.
The `case_level` option set to `true` compares case on a level of its own,
before the other tertiary differences. Tailored characters get the case of
their characters in the root collation.

Han characters are sorted by the order of their Unicode blocks and code
points. The `han_order` option set to `"radical-stroke"` sorts them by radical
and number of strokes instead (the order of CLDR's radical-stroke data, used
by its "unihan" collations). It can only be given to `collator.new`.

The `numeric` option set to `true` sorts sequences of decimal digits by
their numeric value, so that "a2" comes before "a10"; leading zeros are
ignored. The rule setting `[numericOrdering on]` does the same.

The `strength` option gives the number of levels compared: 1 (base letters
only), 2 (also accents), 3 (also case and other variants) or 4 (also variable
characters with `"shifted"`). By default, three levels are compared, and four
with `"shifted"`.

Strings that differ only in ignorable characters, or only in variable
characters with `"blanked"`, are equal for the collator. Set the
`identical_level` option to `true` to order them by their code points (in
NFD) instead.


% More information on a new language support is in the `HACKING.md`
% document in the [`Lua-UCA` Github repo](https://github.com/michal-h21/lua-uca/blob/master/HACKING.md).

### Script reordering

Many languages sort different scripts after the script this language uses. As
Latin based scripts are sorted first, it is necessary to reorder scripts in
such cases.

The `collator_obj:reorder` function takes table with scripts that need to be reordered. 
For example Cyrillic can be sorted before Latin using:

    collator_obj:reorder {"cyrillic"}

In German or Czech, numbers should be sorted after all other characters. This can be done using:

    collator_obj:reorder {"others", "digits"}

The listed scripts are sorted first, in the given order, and the scripts that
are not listed follow in their default order. The special keyword "others"
stands for the scripts that are not listed, so the scripts after it are
sorted at the very end.

Scripts are given by their English names in lowercase, such as "cyrillic",
"greek" or "han", or by their ISO 15924 codes, such as "Cyrl", "Grek" or
"Hani". Hiragana and Katakana are one script ("kana"). The characters before
the letters form the groups "space", "punct", "symbol", "currency" and
"digits" (or "digit"); those that are not listed stay before the others.
The groups are those of CLDR. Characters that are not assigned in Unicode
are sorted with "others". Unknown names, and a script listed twice (also
under another name, such as "hira" and "kana"), are errors.

## Headers for index entries

In some languages, for example Czech, multiple letters may count as one
character. This is the case of the *ch* character. 

Lua-UCA provides function `collator_obj:get_lowest_char()`. It returns table with UTF-8 codepoints 
for correct first character for a given language that can be used for example as an index header.
When normalization is used, the characters are returned in NFC.


    local czech = collator.new(root)
    languages.cs(czech)
    -- first we need to convert string to codepoints
    local codepoints = czech:string_to_codepoints("Chrobák")
    local first_char = czech:get_lowest_char(codepoints)
    -- it should print letters "ch"
    print(utf8.char(table.unpack(first_char)))
    -- you can also specify position of the character
    local second_char = czech:get_lowest_char(codepoints, 2)
    -- it should print letter "h", as it is second codepoint in the string
    print(utf8.char(table.unpack(second_char)))


## Unicode normalization

Strings are normalized to NFD before collation, as the Unicode Collation
Algorithm requires, using the `lua-uni-normalize` library from the
[lua-uni-algos package](https://ctan.org/pkg/lua-uni-algos). It is loaded
in LuaTeX; with stock Lua, no normalization is used.

The normalization method can be changed using the `collation.use_nfc()` and
`collation.use_nfd()` functions.


# What is missing

- Sets in `[suppressContractions]` and `[optimize]` with more than characters
  and ranges (nested sets, properties).
- Canonical closure of the rules: in strings that are not normalized to NFD
  (with `use_nfc()`, or without normalization in stock Lua), tailored
  characters may not get their tailored order.

\iffalse
# Copyright

Michal Hoftich, 2021–2024. See LICENSE file for more details.


\fi
