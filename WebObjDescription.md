### Sample Data

```
ObjectNumber,TextType,Description
1906.9.11,"Gallery Label","Jack Porter, a veteran of the War of 1812 who made a handsome living from Pennsylvania's coal mines, is surrounded by handmade objects, including a corncob pipe, a roughly-hewn wooden bench, and his wife's knitting. As a self-sufficient landholder and businessman, "Squire Jack" embodied an independent and enduring spirit that, by the 1850s, had become an American ideal, celebrated by painters and writers alike. The squire takes his ease on the porch of a substantial home, dressed in a flowered vest, black cravat, and polished boots that signal the rewards of his hard work.<p>Exhibition Label, Smithsonian American Art Museum, 2006"
```
ObjectNumber | TextType | Description  |
--- | --- | --- |
1906.9.11 | Gallery Label | Jack Porter, a veteran of the War of 1812 who made a handsome living from Pennsylvania's coal mines, is surrounded by handmade objects, including a corncob pipe, a roughly-hewn wooden bench, and his wife's knitting. As a self-sufficient landholder and businessman, "Squire Jack" embodied an independent and enduring spirit that, by the 1850s, had become an American ideal, celebrated by painters and writers alike. The squire takes his ease on the porch of a substantial home, dressed in a flowered vest, black cravat, and polished boots that signal the rewards of his hard work.<p>Exhibition Label, Smithsonian American Art Museum, 2006
1911.4.1 | Exhibition Label | The ship and sled team in this image belonged to Frederic Church's friend, polar explorer Dr. Isaac Hayes. Hayes had led an Arctic expedition in 1860, and gave his sketches from the trip to the artist as inspiration for this painting. Hayes returned from his voyage to find the country in the thick of the Civil War, and in a rousing speech vowed that "God willing, I trust yet to carry the flag of the great Republic, with not a single star erased from its glorious Union, to the extreme northern limits of the earth." Viewers understood Church's painting of the Aurora Borealis (also known as the northern lights) as a portent of disaster, a divine omen relating to the conflict.<p>Exhibition Label, Smithsonian American Art Museum, 2006 |
___

### Model Screenshot
[Click here to view the model screenshot](https://github.com/InformationIntegrationGroup/saam-lod/blob/master/crm-models/sreenshot/WebObjdescription.png)

### Semantic Types
#### Object_URI
*PyTransform* 
```
return "object/"+getValue("ObjectNumber")
```
*Mapping* `classLink` of `E22_Man-Made_Object1`

Pedro: there is a more elegant way to do this by defining a PyTransform to map each of the values in TextType to the corresponding  PE_ property. 
Then, use the `specifies specialization for edge` feature in the semantic types dialog to tell Karma to use the corresponding property. I can show Jane how to do this.

### Object Properties

Source `E22_Man-Made_Object1` property `PE_has_note_researchnotes` target `column "ResearchNotes"`

Source `E22_Man-Made_Object1` property `PE_has_note_luceobjectquote` target `column "LuceObjectQuote"`

Source `E22_Man-Made_Object1` property `PE_has_note_exhibitionlabel` target `column "ExhibitionLabel"`

Source `E22_Man-Made_Object1` property `PE_has_note_videoclip` target `column "VideoClip"`

Source `E22_Man-Made_Object1` property `PE_has_note_lucecenterlabel` target `column "LuceCenterLabel"`

Source `E22_Man-Made_Object1` property `PE_has_note_newacquisitionlabel` target `column "NewAcquisitionLabel"`

Source `E22_Man-Made_Object1` property `PE_has_note_gallerylabel` target `column "GalleryLabel"`

Note: We add seven columns to the table by transformation. The example is:

```
*column: GalleryLabel
*pyTransform
if getValue("TextType").find("Gallery Label")>=0:
    return getValue("Description")
```


### SAAM Ontology

#### PE_has_note_exibitionlabel
```
   <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_has_note_exibitionlabel">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E22_Man-Made_Object"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P3_has_note"/>
        <rdfs:label>exibition label</rdfs:label>
    </owl:DatatypeProperty>
```

#### PE_has_note_gallarylabel
```
   <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_has_note_gallarylabel">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E22_Man-Made_Object"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P3_has_note"/>
        <rdfs:label>gallary label</rdfs:label>
    </owl:DatatypeProperty>
```

#### PE_has_note_newacquisitionlabel
```
   <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_has_note_newacquisitionlabel">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E22_Man-Made_Object"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P3_has_note"/>
        <rdfs:label>new acquisition label</rdfs:label>
    </owl:DatatypeProperty>
```

#### PE_has_note_researchnotes
```
    <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_has_note_researchnotes">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E22_Man-Made_Object"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P3_has_note"/>
        <rdfs:label>research notes</rdfs:label>
    </owl:DatatypeProperty>
```

#### PE_has_note_lucecenterlabel
```
   <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_has_note_lucecenterlabel">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E22_Man-Made_Object"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P3_has_note"/>
        <rdfs:label>luce center label</rdfs:label>
    </owl:DatatypeProperty>
```

#### PE_has_note_luceobjectquote
```
    <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_has_note_luceobjectquote">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E22_Man-Made_Object"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P3_has_note"/>
        <rdfs:label>luce object quote</rdfs:label>
    </owl:DatatypeProperty>
```

#### PE_has_note_videoclip
```
    <owl:DatatypeProperty rdf:about="http://collection.americanart.si.edu/id/ontologies#PE_has_note_videoclip">
        <rdfs:domain rdf:resource="http://www.cidoc-crm.org/cidoc-crm#E22_Man-Made_Object"/>
        <rdfs:subPropertyOf rdf:resource="http://www.cidoc-crm.org/cidoc-crm#P3_has_note"/>
        <rdfs:label>video clip</rdfs:label>
    </owl:DatatypeProperty>
```
Note: There are seven different types of description:
```
Research Notes
Luce Object Quote
Exhibition Label
Video Clip
Luce Center Label
New Acquisition Label
Gallery Label
```

### RDF Example
```
<object/1906.9.11> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://www.cidoc-crm.org/cidoc-crm/E22_Man-Made_Object> .
<object/1906.9.11> <http://collection.americanart.si.edu/id/ontologies#PE_has_note_gallerylabel> "Jack Porter, a veteran of the War of 1812 who made a handsome living from Pennsylvania's coal mines, is surrounded by handmade objects, including a corncob pipe, a roughly-hewn wooden bench, and his wife's knitting. ..." .
```

 