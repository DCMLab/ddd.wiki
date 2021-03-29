## Workflow

### Choose document
1. Pick a source
1. Pick a page

### Segmentation 

1. Change to "Segmentation view"
1. Delete all redundant segments
1. Split into several TextRegions and other regions
1. In case a horizontal or vertical split is not possible, use the Polygon split but make sure that it completely separates the preceding from the following regions.
1. Declare Element type (e.g. TextRegion, Music)

### Transkription

...

## General points 

1. We are not interested in a digital edition that reproduces the sources as closely as possible but in an edition that represents the content of the texts. As such, we do not transcribe title pages, tables of contents, indices etc. Those can be automatically generated from metadata and structural markup.
1. Table of Contents and other types of non-content pages (i.e. index, corrections) will not be transcribed.
1. In documents which contain a "corrections" page, the correction will be carried out in the transcription, if possible.
1. Transcriptions of "pagenumber" elements should only contain an arabic or roman numeral, disregarding graphical choices such as "- 6 -" or "1.".
1. We do transcribe the following textual markup: _italics_, *boldface*, and l e t t e r s p a c e d, possibly nested, e.g. "_This is **really, r e a l l y** important_". A change of font in the source (e. g. roman font interjected into Fraktur text), will not be represented as textual markup.
1. In terms of textual markup on emphases, headings, notenames etc., the transcription will try to follow the stylistic choices of the original where possible, except when it interferes with one of the guidelines here mentioned.
1. No spaces before commas (","), semicolons (";"), colons (":"), question marks ("?"), exclamation marks ("!"), etc.
1. Spaces around dashes ("-" and "--") as in the source.
1. Punctuation after a highlighted unit should not be included in the textStyle tag, unless it is actually highlighted as well.
1. Ratios such as "80:81", often appearing as "80 : 81" in texts, should be represented without spaces around the ":" - at least until a way to use non-breakable spaces be discovered.
1. When a source, due to being written in Fraktur font, uses a double line as a dash, the transcription will modernize it to a single dash. (i. e. "C dur=Tonart" becomes "C dur-Tonart")
1. Sometimes there is something printed on the pages that stems from the printing or digitization procedure and which is not part of the text written by the author (e.g. "Riemann, Harmonielehre, 3", "Digitized by Google", etc.). We do **not** transcribe this.
1. Separators, such as long lines or a sequence of asterisks between chapters or illustrative images are not to be transcribed.
1. New paragraphs should be split in different TextRegions and marked as "paragraphs" when they indicate thematically closed units (e. g. Weitzmann (1860 and 1861) where the separation is indicated by the space at the beginning of the line).

## Specific markup

1. Where a part of the original page appears to be missing from the scan, it will be indicated by using the structure type "missing", to be later supplemented from a different source.

### Musical expressions

Often, our sources contain specific musical symbols and expressions that are difficult or impossible to transcribe using Transkribus. We will mark them up with a specific tag (to be determined) and at a later stage replace them with appropriate LaTeX markup which should be powerful enough to cover all cases.

For example, Riemann (1880), p. 37 has these symbols inline: ![](https://user-images.githubusercontent.com/43856420/103763619-63e11800-501a-11eb-9588-4dfa8707edd9.png), which we can transkribe as `$\bcancel{g}^{\text{7}}$, $\bcancel{a}^{\text{VII}}$;` 

### Super-script and sub-script prefixes and suffixes for musical letters

Sometimes, authors may use dashes in front of note-names to indicate certain meanings. (i. e. "Ideen zu einer Lehre der Tonvorstellungen", page 25). On said page, the author enumerates different series of notes in brackets, each with a modifying prefix associated with it. In such cases, one should try and match the text by using super- and subscript for each of the 3-, 2-, - type symbols. For consistency's sake, "_f" is always represented as "-f", but with the "-" being subscript", as opposed to a normal underscore without sub-script.