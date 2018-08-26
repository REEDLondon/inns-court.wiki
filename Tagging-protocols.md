## CURRENCY:
If currency: `<measure type="currency">[payment]</measure>` 
** This will apply whether a payment appears in a body of text, a list, a table, etc.

## TABLES:
Cells in tables (e.g., items that are paid) reflect the rendering from the original document. Therefore, if the contents of a cell are right aligned they should be presented as `<cell rend="right">[text]</cell>`. 
By default, cell alignment is left, therefore does not need to be tagged as left-aligned.
If cell alignment is centered, then it should be tagged as `<cell rend="center">[text]</cell>`
(the same applies at table level).

Cells in tables where there is an uneven number of rows (e.g., three rows on one side connected by a curly brace to two rows on the other) are managed thus:
* The first cell on the (two rows) side is placed at the same level as the first cell on the three rows side.
* The bracket cannot be presented as such, but can be indicated as an attribute of the cell, such that `<cell rend="right_brace">`. Example:
`<table>`<br />
`<row>`<br />
`<cell>text from first row of three</cell>`<br />
`<cell rend="right_brace">text from first row of two</cell>`<br />
`</row>`<br />
`<row>`<br />
`<cell>text from second row of three</cell>`<br />
`<cell>text from second row of two</cell>`<br />
`</row>`<br />
`<row>`<br />
`<cell>text from third row of three</cell>`<br />
`<cell></cell>`<br />
`</row>`<br />
`</table>`

## ENDNOTES:
For endnotes, we are tagging placeholder pointer thus: `<ptr type="endnote" target="endnote:RLE12345"/>` where the endnote points to an xml:id in the endnote.xml file. Once ingested into CWRC-Writer, we will add the notes directly to the record that includes the endnote.