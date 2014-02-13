### Sample Data

```

```

___

### Semantic Types
#### Object_URI
*PyTransform* 
```
return "object/"+getValue("ObjectNumber")
```
*Mapping* `classLink` of `E22_Man-Made_Object1`

### Object Properties

Source `E22_Man-Made_Object1` property `PE_has_note_researchnotes` target `column "ResearchNotes"`

Source `E22_Man-Made_Object1` property `PE_has_note_luceobjectquote` target `column "LuceObjectQuote"`

Source `E22_Man-Made_Object1` property `PE_has_note_exhibitionlabel` target `column "ExhibitionLabel"`

Source `E22_Man-Made_Object1` property `PE_has_note_videoclip` target `column "VideoClip"`

Source `E22_Man-Made_Object1` property `PE_has_note_lucecenterlabel` target `column "LuceCenterLabel"`

Source `E22_Man-Made_Object1` property `PE_has_note_newacquisitionlabel` target `column "NewAcquisitionLabel"`

Source `E22_Man-Made_Object1` property `PE_has_note_gallerylabel` target `column "GalleryLabel"`

Note: We add seven columns to the table by transformation. The example is:

*column: GalleryLabel*

*pyTransform*
```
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
 