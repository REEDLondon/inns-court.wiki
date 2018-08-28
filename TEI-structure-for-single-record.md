This is the TEI structure for a single REED London record. There can be one or more records in a TEI file; if so, this structure should be repeated as is. If there is a set of records from a single folio or sheet, then subsequent records within the set - or - there is a transcription and a translation, the further structured TEI should start at the `<div type=.."> ` point in the structure.
Please contact Diane Jakacki, dkj004@bucknell.edu with questions. (dated: 03/24/2018)

`   <text ana="taxon:[name_of_source]" type="record" xml:id="RL1234">`<br />
      `<body>`<br />
         `<head>[Document Name - human readable]`<br />
            `<date from-iso="YYYY" to-iso="YYYY">YYYY-YYYY</date></head> `<br />
         `<div type="transcription"  xml:lang="en">`<br /> (this should be the language in which the record is written - for transcriptions, the language occurs at the div level. Always use two-letter language code)<br />
            `<head> sheet or folio<supplied>supplied from text</supplied></head>`<br />
            `<pb n="number" type="sheet"/>`<br />
         `</div>`<br />
      `</body>`<br />
   `</text>`

* Where after `<head>` remove brackets and add the name of the document (in human-readable format)
* Where `<date>` includes either from-iso and to-iso for date range or when-iso when date is known (in machine readable format)
* Where `<text ana=" ..>` includes the following:
* * [name_of_source] could be an Inn (grays_inn), correspondence (letter), etc.
* * RL1234 is replaced by unique document identifier from taxonomy
* * RLPIC1 refers to the print volume ... in the first case of REED Inns of Court
* *  p. or pp. includes the page number or page range on which the record or record set can be found in the print volume
* *  "six number code" is replaced by the unique document identifier
* Where `<div type="transcription">` is checked to confirm if this is a transcription or translation
* Where "sheet or folio" is checked to confirm that this is either a single-sheet or folio
* Where "supplied from text" is replaced by the headnote from the print volume
* Where `<pb n="number">` is the folio or sheet number from the print volume
* Where `<type>` is checked to confirm that this is a folio or sheet