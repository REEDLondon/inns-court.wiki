If currency: `<measure type="currency">[payment]</measure>` 
** This will apply whether a payment appears in a body of text, a list, a table, etc.

Cells in tables (e.g., items that are paid) reflect the rendering from the original document. Therefore, if the contents of a cell are right aligned they should be presented as `<cell rend="right">[text]</cell>`. 
By default, cell alignment is left, therefore does not need to be tagged as left-aligned.
If cell alignment is centered, then it should be tagged as `<cell rend="center">[text]</cell>`
(the same applies at table level).

For endnotes, we are tagging placeholder pointer thus: `<ptr type="endnote" target="endnote:RLE12345"/>` where the endnote points to an xml:id in the endnote.xml file. Once ingested into CWRC-Writer, we will add the notes directly to the record that includes the endnote.