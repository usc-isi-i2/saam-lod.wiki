### Sample Data

```
ConstituentID,TextType,BioDsp,PrimaryBio
218, "Luce Artist Quote"," <p>“I hold that in a perfect work of art the artist’s own imagination should be depicted, but in so unobtrusive a manner as to require to be looked for, but when found, not to be mistaken.” Thomas Ball, <i>My Fourscore Years</i></p>",  NULL 

```
ConstituentID | TextType | BioDsp | PrimaryBio
--- | --- | --- | --- |
134 | Artist Biography | <p>Born in Romania. Immigrated to the United States at age twenty-two. Painter known for his use of vibrant color and brushwork.</p><p>Nora Panzer, ed. <i>Celebrate America in Poetry and Art</i> (New York and Washington, D.C.: Hyperion Paperbacks for Children in association with the National Museum of American Art, Smithsonian Institution,  1994)</p> | NULL
1020 | Luce Artist Biography | <p>Sarah Eakin Cowan studied in Paris before embarking on a career as a miniaturist and painter of full-scale portraits. She settled in New York for several years, then traveled around the country making a book of silhouettes of famous people.</p> | NULL
218 | Luce Artist Quote | <p>“I hold that in a perfect work of art the artist’s own imagination should be depicted, but in so unobtrusive a manner as to require to be looked for, but when found, not to be mistaken.” Thomas Ball, <i>My Fourscore Years</i></p> | NULL |

### Model Screenshot
[Click here to view the model screenshot](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/WebArtistBio-new.PNG)

### Semantic Types
#### PersonInstitution_URI
*PyTransform* 
```
return "person-institution/"+getValue("ConstituentID")
```
*Mapping* `classLink` of `E21_Person1`

### Object Properties

Source `E21_Person1` property `PE_has_note_artistbio` target `column "ArtistBio"`

Source `E21_Person1` property `PE_has_note_primaryartistbio` target `column "PrimaryBio"`

Source `E21_Person1` property `PE_has_note_luceartistbio` target `column "LuceArtistBio"`

Source `E21_Person1` property `PE_has_note_luceartistquote` target `column "LuceArtistQuote"`

Note: There are three different text types, which are "artist bio","luceartist bio", and "luce artist quote". If a person has more than one records of artist bio, one record is marked as "primary bio". So we add four columns to the initial table by transformation.
#### ArtistBio
*PyTransform* 
```
n=getValue("TextType").find("Artist Biography")
if(n>=0):
    if getValue("PrimaryBio"):
        if  getValue("PrimaryBio").find("Primary")>=0:
            return ""
        else:
             return getValue("BioDsp")
    else:
        return getValue("BioDsp")
else:
    return ""
```
#### LuceArtistBio
*PyTransform* 
```
s=getValue("TextType")
if (s.find("Luce Artist Biography")>=0):
    return getValue("BioDsp")
else:
    return ""
```

#### LuceArtistQuote
*PyTransform* 
```
s=getValue("TextType")
if (s.find("Quote")>=0):
    return getValue("BioDsp")
else:
    return ""
```

#### PrimaryArtistBio
Pedro: it would be clearer to define a new column rather than replace the word `Primary` with the bio.

Jane: it has been modified according to this suggestion.

*PyTransform* 
```
n=getValue("TextType").find("Artist Biography")
m=getValue("PrimaryBio").find("Primary")
if (n>=0) and (m>=0):
    return getValue("BioDsp")
else:
    return ""
```

### SAAM Ontology

#### PE_has_note_artistbio
```
   <owl:DatatypeProperty rdf:about="http://collecion.americanart.si.edu/id/ontologies#PE_has_note_artistbio">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E39_Actor"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P3_has_note"/>
    </owl:DatatypeProperty>
```
    
#### PE_has_note_luceartistbio
```
    <owl:DatatypeProperty rdf:about="http://collecion.americanart.si.edu/id/ontologies#PE_has_note_luceartistbio">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E39_Actor"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P3_has_note"/>
    </owl:DatatypeProperty>
```

#### PE_has_note_luceartistquote
```
    <owl:DatatypeProperty rdf:about="http://collecion.americanart.si.edu/id/ontologies#PE_has_note_luceartistquote">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E39_Actor"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P3_has_note"/>
    </owl:DatatypeProperty>
```

#### PE_has_note_primaryartistbio
```
    <owl:DatatypeProperty rdf:about="http://collecion.americanart.si.edu/id/ontologies#PE_has_note_primaryartistbio">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E39_Actor"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P3_has_note"/>
    </owl:DatatypeProperty>
```

### RDF Example
```
<person-institution/26> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E21_Person> .
<person-institution/26> <http://collection.americanart.si.edu/id/ontologies#PE_has_note_primaryartistbio> "<P>The works of basket maker Mary Adams represent the ingenious marriage of traditional Mohawk crafts with contemporary popular forms. Adams, who is in her sixties, teaches basketry at the local reservation museum )</P>" .
<person-institution/26> <http://collection.americanart.si.edu/id/ontologies#PE_has_note_artistbio> "<P>Mary Adams's life\u301Eher dual Mohawk and Catholic heritage\u301Eis interwoven with her splint ash and sweet grass baskets. ..." .

```