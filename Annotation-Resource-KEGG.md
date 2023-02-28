## Kyoto Encyclopedia of Genes and Genomes (KEGG)

---

**Objective**: Find an annotation data set for human genes and its related information

**Time estimated:** 2 h; **taken** 3 h;

**Date started:** 2023-2-21 ; **completed**: 2023-2-27

---

**1. What sort of data is it? What sort of information does it offer us?**

- [KEGG](https://www.genome.jp/kegg/) is a standardized database resource for understanding high-level functions and utilities of the biological system, such as the cell, the organism and the ecosystem, from genomic and molecular-level information. It is a valuable resource for researchers to understand the functions and interactions of genes and proteins in different biological systems that is curated using combination of computational methods and manual curation.

- KEGG is divided into four main categories offering:
    1. systems information: consists of pathways, functional hierarchies, reactions, and other biological processes, including the genes and proteins involved.
    2. genomic information: contains information on the complete genomes of various organisms, including sequence data, gene annotations, and functional orthologs.
    3. chemical information: focus on small molecules like metabolites or enzymes, including their structures, functions, and interactions with biological systems.
    4. health information: outlines disease pathways and other disease-related information, like drug targets, network variations, and disease genes.

2. **When and where was it published? Was it published?**

    - Since 1995, the KEGG database has been in development by [Kanehisa Laboratories](https://www.kanehisa.jp/) under the Human Genome Program of the Ministry of Education, Science, Sports and Culture in Japan [(Kanehisa, 1996)](https://www.kanehisa.jp/docs/archive/stj.pdf).

    - The initial publication on KEGG is in Nucleic Acids Research with title *KEGG: Kyoto Encyclopedia of Genes and Genomes* [(Kanehisa, 2000)](https://doi.org/10.1093/nar/28.1.27)

3. **Is this annotation set updated regularly or is it a static source?**

    - KEGG is updated on a daily basis, and there is a formal release with version number every one to three months, the release notes is [here](https://www.kegg.jp/kegg/docs/relnote.html).

4. **Where can I find this data? (link to the download web address or ftp site or publication where it can be found)**

    - KEGG can be found online in [https://www.kegg.jp/kegg/](https://www.kegg.jp/kegg/) , there is a mirror website [GenomeNet website](https://www.genome.jp/kegg/).

    - An introductory document for retrieving html files from and creating links to KEGG can be found [here](https://www.kegg.jp/kegg/docs/weblinks.html).

    - Details of the REST-style API to KEGG can be found [here](https://www.kegg.jp/kegg/rest/keggapi.html).

5. **How is the data formatted and released? Does it exist in some sort of standard file format?**

    - The data of KEGG stored in a database format, where each entry is associated with a KEGG object identifier. It is also released in file formats that can be downloaded according to needs, for example:

        - **KGML (KEGG Markup Language):** an XML-based file format of the KEGG pathway maps. It is a standardized format for KEGG graph objects, enables automatic drawing of KEGG pathways, and facilities downstream analysis and modeling of protein networks and chemical networks.

        - **KEGG BRITE files**: Tab-delimited text files are called [hierarchical text (htext) files](https://www.kegg.jp/kegg/kegg3b.html) , supplemented with BRITE table files using html tables. They provide information about functional hierarchies on various biological objects in KEGG.

6. What identifiers are associated with these annotations?

    - A unique KEGG object identifier (kid) consisting of a database-dependent prefix and a five-digit number, which is unique across the KEGG databases, is associated with each annotation.

    - There are various database-dependent prefix, according to the KEGG Database chosen, listing below:
        
        
        | Database | Object Identifier |
        | --- | --- |
        | KEGG PATHWAY | map number |
        | KEGG GENES | locus_tag / GeneID |
        | KEGG ENZYME | EC number |
        | KEGG COMPOUND | C number |
        | KEGG REACTION | R number |
        | KEGG GENOME | organism code / T number |
        | KEGG ORTHOLOGY | K number |
        | KEGG GLYCAN | G number |
        | KEGG RPAIR | RP number |
        | KEGG BRITE | br number |
        | KEGG DRUG | D number |
        | KEGG MODULE | M number |
        | KEGG DISEASE | H number |
        | KEGG RCLASS | RC number |
        | KEGG EDRUG | E number |
        | KEGG ENVIRON | E number |
        | KEGG DGROUP | DG number |
        | KEGG NETWORK | N number / nt number |
        | KEGG VARIANT | GeneID+variant number |
    - Exceptions are GENES and variant identifiers and EC numbers for enzymes, they follow the general form of the DBGET retrieval system. Each entry in DBGET is identified by
        
        > \<database\>:\<entry\>
        > 

---

Summary: Successfully record details of annotation source KEGG

---

References:

Kanehisa, M.; Toward pathway engineering: a new database of genetic and molecular pathways. Science & Technology Japan, No. 59, pp. 34-38 (1996). [[pdf](https://www.kanehisa.jp/docs/archive/stj.pdf)]

Kanehisa M. (1997). A database for post-genome analysis. *Trends in genetics : TIG*
, *13*(9), 375–376. [https://doi.org/10.1016/S0168-9525(97)01223-7](https://doi-org.myaccess.library.utoronto.ca/10.1016/S0168-9525(97)01223-7)

Kanehisa, M. (2000). Kegg: Kyoto encyclopedia of genes and genomes. *Nucleic Acids Research*, *28*(1), 27–30. https://doi.org/10.1093/nar/28.1.27