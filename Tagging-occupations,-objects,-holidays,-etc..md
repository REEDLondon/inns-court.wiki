The protocol for tagging entities beyond people, places, and organizations is as follows:<br />
`<name type="[entitytype]" ana="[reed:[entity]]">text being tagged</name>` 

For example:<br />
`<name type="occupation" ana="reed:vizardMaker">vizard maker</name>`<br />
`<name type="object" ana="reed:flute">flute</name>`<br />
`<name type="holiday" ana="reed:christmas">Christmas</name>`

This can also be cwrc:[entity] if it has already been created in the CWRC ontology).<br />
For example:<br />
`<name type="occupation" ana="cwrc:shopkeeper">shop keeper</name>`

*** This needs to be corrected to reflect that the @ana is going to point to the CWRC occupation ontology