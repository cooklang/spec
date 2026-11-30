# Cooklang EBNF description

Grammar of a `.cook` recipe file, as described in the [specification](README.md). The notation is listed under [Symbols](#symbols).

```ebnf
recipe = [ front matter ], { blank line | section line | note | step } ;

(* YAML (https://yaml.org/spec/1.2.2/), only at the very beginning of the file *)
front matter = fence, new line character, yaml, fence, line end ;
fence        = "---", { white space } ;
yaml         = ? YAML document, none of its lines is a fence ? ;

(* takes one line; the name is plain text, with no ingredients, cookware or timers in it *)
section line = "=", { "=" }, [ section name ], { "=" }, { white space }, line end ;
section name = { escape | hard break | character - "=" }- ;

(* notes and steps are paragraphs: lines that follow one another with no blank line between them *)

(* a paragraph that starts with ">"; it has no ingredients, cookware or timers in it *)
note        = note marker, note text, line end ;
note marker = ">" ;

(* inline formatting in notes; which delimiters open and close emphasis, and
   how they pair, follows CommonMark 0.31.2 and can't be expressed here *)
note text   = { strong | emphasis | link | note item } ;
strong      = ( "**", note text, "**" ) | ( "__", note text, "__" ) ;
emphasis    = ( "*", note text, "*" )   | ( "_", note text, "_" ) ;
link        = "[", note text, "]", "(", { link space }, destination, [ { link space }-, title ], { link space }, ")" ;
(* without "<" and ">", the destination ends at white space, escaped or not *)
destination = ( "<", { note item - "<" - ">" }, ">" ) | { [ "\" ], character - white space }- ;
title       = ( '"', { note item - '"' }, '"' )
            | ( "'", { note item - "'" }, "'" )
            | ( "(", { note item - ")" }, ")" ) ;

(* a later line of the note can start with a marker of its own, but not after a hard break *)
note item   = escape | character | soft break, [ note marker ] | hard break ;
link space  = white space | soft break, [ note marker ] ;

(* any other paragraph *)
step = { ingredient | cookware | timer | text item }-, line end ;

(* an ingredient whose name starts with "./" or "../" is a reference to another recipe *)
ingredient           = one word ingredient | multiword ingredient ;
one word ingredient  = "@", [ optional marker ], one word component, [ preparation ] ;
multiword ingredient = "@", [ optional marker ], multiword component, [ preparation ] ;

cookware             = one word cookware | multiword cookware ;
one word cookware    = "#", [ optional marker ], one word component ;
multiword cookware   = "#", [ optional marker ], multiword component ;

(* marks the ingredient or cookware as optional; not part of the name *)
optional marker      = "?" ;

(* follows the ingredient directly, with no white space in between *)
preparation          = "(", { text item - ")" }, ")" ;

timer                = no name timer | one word timer | multiword timer ;
no name timer        = "~", no name component ;
one word timer       = "~", one word component ;
multiword timer      = "~", multiword component ;

no name component    =                            "{", amount, "}" ;
one word component   = word,                    [ "{", [ amount ], "}" ] ;
multiword component  = name start, { name item }, "{", [ amount ], "}" ;

(* a multiword name runs up to the "{" and cannot hold the start of another component *)
name start = escape | character - white space - "{" - "@" - "#" - "~" ;
name item  = name start | white space | line break ;

amount       = { white space }, [ fixed marker ], quantity, [ "%", units ] ;
units        = { text item - "}" } ;

(* keeps the quantity as written when the recipe is scaled *)
fixed marker = "=" ;

(* tried in order against the whole quantity, surrounding white space trimmed:
   a quantity that matches range is a range, else one that matches number is
   a number, else it is text *)
quantity = range | number | { text item - "%" - "}" }- ;
range    = number, { white space }, range separator, { white space }, number ;

range separator = "-" | "–" | "—" ;  (* U+002D hyphen-minus, U+2013 en dash, U+2014 em dash *)

number         = decimal | mixed number | fraction | integer ;
integer        = "0" | non-zero digit, { digit } ;
decimal        = [ integer ], ".", digit, { digit } ;
fraction       = integer, { white space }, "/", { white space }, integer ;
mixed number   = integer, { white space }-, fraction ;
digit          = "0" | non-zero digit ;
non-zero digit = "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;

word      = { character - white space - punctuation character }- ;
text item = escape | character | line break ;

(* the character after the "\" is plain text *)
escape = "\", character ;

line break = soft break | hard break ;

(* a new line inside a paragraph, read as a space: the line after it is not blank and does not start with "=" *)
soft break = new line character ;

(* an escaped new line, kept as a line break: the text after it goes on as the same line *)
hard break = "\", new line character ;

blank line = { white space }, line end ;
line end   = new line character | ? end of file ? ;

character = ? any character except new line character ? ;

(* https://en.wikipedia.org/wiki/Template:General_Category_(Unicode) *)
new line character    = ? newline characters (U+000A ~ U+000D, U+0085, U+2028, and U+2029), U+000D U+000A counts as one ? ;
white space           = ? Unicode General Category Zs and CHARACTER TABULATION (U+0009) ? ;
punctuation character = ? Unicode General Category P* ? ;

(* comments are not part of the text and can appear anywhere after the front matter; a "\" inside one is not an escape *)
line comment  = "--", { character } ;
block comment = "[-", ? any characters except the sequence "-]" ?, "-]" ;
```

# Notes

The grammar alone allows more than one reading of some input. These rules settle it:

* The front matter is split off first. Comments and escapes are then found from left to right, whichever starts first: a `\` inside a comment belongs to the comment, and an escaped `-` or `[` starts no comment, as in `a\--b` and `\[- not a comment -]`. The comments are removed, and the rest is parsed after that. A line that holds only a comment is therefore a blank line.
* A `\` before a character is always an escape, and a `\` before a new line is always a hard break. An escaped character is plain text: it is no marker, and it starts and ends nothing. `\@salt` is text, `@sea salt\{x{}` is an ingredient named `sea salt{x`, and `\= Tips` and `\> Tip` are steps. In a note it never opens or closes formatting.
* Blocks are tried in the order blank line, section line, note, step. A line that starts with `=` is always a block of its own: a section line when it fits the rule, a one-line step when it does not.
* A hard break does not end the line. The text after it is never read as a blank line or a section line, and a `>` there is not a note marker.
* `@`, `#` and `~` start an ingredient, cookware or timer only when the text after them fits one of the rules, and the longest fit is taken: `@ground black pepper{}` is one ingredient, `@salt and @pepper{}` is two. Otherwise the character is plain text, as in `@ example{}`.
* A `?` straight after `@` or `#` is always the optional marker, and a `=` that opens an amount is always the fixed marker.
* White space around a name, section name, quantity or units is not part of it. Braces that hold only white space hold no amount.
* A `>` that starts a later line of a note is always a note marker. The markers and the white space after them are not part of the note's text, and formatting is read once they are dropped and the lines are joined: `*very` on one line and `> important*` on the next make one emphasis.
* In a note, `*` and `_` are formatting only where the CommonMark rules pair them, and `[` and `]` only when a destination in parentheses follows them. Anywhere else they are plain text, as in `*Use fine sea salt` and `[tips]`.
* A line that starts with `>>` is the deprecated one-line metadata form, `>> key: value`, and not a note. The front matter replaces it and this grammar does not cover it.

# Symbols

|**Usage**|**Notation**
:-----:|:-----:
definition |<code>**=**</code>
concatenation |<code>,</code>
termination |<code>;</code>
alternation |<code>&#124;</code>
optional |<code>[ ... ]</code>
repetition |<code>{ ... }</code>
repetition (at least 1) |<code>{ ... }-</code>
grouping |<code>( ... )</code>
terminal string |<code>" ... "</code>
terminal string |<code>' ... '</code>
comment |<code>(* ... *)</code>
special sequence |<code>? ... ?</code>
exception |<code>-</code>
