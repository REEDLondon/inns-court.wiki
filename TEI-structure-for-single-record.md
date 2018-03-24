`   <text ana="taxon:letter" type="record">`<br />
      `<body xml:lang="eng">`<br />
         `<head>[Document Name - human readable]`
            `<date from-iso="YYYY" to-iso="YYYY">YYYY-YYYY</date>`
            `<seg ana="taxon:RL1234" corresp="taxon:RLPIC1 pp. numbers">six number code</seg></head>`
         `<div type="transcription">`
            `<head> sheet or folio<supplied>supplied from text</supplied></head>`
            `<pb n="number" type="sheet"/>`

         `</div>`
      `</body>`
   `</text>`

Where after <head> remove brackets and add the name of the document (in human-readable format)
Where <date> includes either from-iso and to-iso for date range or when-iso when date is known (in machine readable format)
Where <seg ana=" .. includes the following:
* RL1234 is replaced by unique document identifier from taxonomy
* RLPIC1 refers to the print volume ... in the first case of REED Inns of Court
* p. or pp. includes the page number or page range on which the record or record set can be found in the print volume
* "six number code" is replaced by the unique document identifier
Where <div type="transcription"> is checked to confirm if this is a transcription or translation
Where "sheet or folio" is checked to confirm that this is either a single-sheet or folio
Where "supplied from text" is replaced by the headnote from the print volume
Where <pb n="number"> is the folio or sheet number from the print volume
Where <type> is checked to confirm that this is a folio or sheet