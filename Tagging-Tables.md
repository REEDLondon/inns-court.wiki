When tagging tables that represent lists of payment, tables should be structured thus:

`<table><br />`
`<row><br />`
`<cell>SOME TEXT</cell><br />`
`<cell rend="right">SOME NUMBER</cell><br />`
`</row><br />`
`</table>`

In cases where there is only text but no currency amount, still place `<cell rend="right"></cell>` with no content between the tags.

Unless it is clear that the text in the left cell should be broken into two lines, let text wrap.