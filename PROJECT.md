# NOTES from lecture
## prev. lecture
- pubmed of studies, look at hla-b27
- data availabilty statement
- hla-b27 omics
- keyword excession or data analysis
    excession numer e ntab, gse,... to find data in data repositories
- design: look for data that contain disease and healthy people with annotation on hla b27 status
    - get 4 groups: healthy with, healthy without, ill with, ill without
    - how many samples are there? at least 12-15 per group
    - must studies have low sample number - not enough money
    - do the pipeline: normalzation, read into r, diferentially express features, pathways,...
    - discrimentating factors: mix -omics package -> allows to construct classifiers using multivariant methods
        - which genes drive this? 
        - diseased vs non-diseased state
        - put into conext: pathway database
- look up for group at meduni - do they have -omics data i could use?
- impute missing values? no, try to avoid, oone exception: 

- presentation:
    - short intro - put everything into biological context
    - short materials and methods - as few formulas as possible, describe data
    - results - include pictures of the data plotting etc.
    - short conclusion - put results back into biological context
    
    - simply ask for meetings if needed

4% bis 10 % der mitteleuropäischen Bevölkerung sind HLA-B27-positiv. 

Wichtige Fakten zur Häufigkeit
Prozentsatz: In Europa tragen rund 6 % bis 8 % (in manchen Regionen bis zu 10 %) aller Menschen das genetische Merkmal HLA-B27 im Blut. 

Keine Krankheit: HLA-B27 ist ein vererbtes Eiweißmerkmal auf der Oberfläche weißer Blutzellen und keine Erkrankung. Die große Mehrheit (ca. 90 % bis 95 %) der HLA-B27-positiven Menschen bleibt das ganze Leben über völlig gesund. 

Zusammenhang mit Rheuma: Das Merkmal tritt gehäuft bei bestimmten rheumatischen Erkrankungen auf. Zum Beispiel sind rund 90 % bis 95 % der Menschen mit Morbus Bechterew (Spondylitis ankylosans) HLA-B27-positiv. Umgekehrt entwickelt aber nur ein kleiner Bruchteil (ca. 5 % bis 7 %) der HLA-B27-Träger tatsächlich Morbus Bechterew. 

## 23.11.26 - NOTES FOR DATASETS & USAGE IN PROJECT
- counts matrix
- erstmal in datenstruktur einlesen
- co28
- final annotation table
- paper für weitere infos
- seurat library - tools for single cell genomics
- normalize dna, count rna, ... clustering wenn mögl übernehmen
- pathway analysis

- my dataset:
    - good size
    - good to have second one for val - but only one is alright too
    - illumina ht-12 v3.0 and another - can integrate easily
    - smaller ds as validation set then as proposed if wanted
        - potential issue: is this really validating? technology use can have big impact on results, could also glue them together though
    - feature annot file
    - identifier
    - samoke metadata stuff look up illumn stuff, read files into r, differentiqlly exoress genes, cluster profile stuff, 
    - look into sample details: unkown or whatever?
    - underpowered possibly
    - find pairs and difference bet.healthy and dis, find rekationship bewteen + path
