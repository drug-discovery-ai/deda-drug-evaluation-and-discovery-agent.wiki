## Motivation and Background
Our goal is to reduce hallucinations in GenAI-generated responses when exploring information related to drug discovery. We chose this field because it demands _accuracy_, _traceability_, and _reliable_ resources. Researchers depend on solid, verifiable data to make decisions throughout the R&D process.

To address this, we built a system powered by both Model Context Protocol (MCP) and Langchain that connects LLMs to trusted, open-source biomedical databases. This ensures answers are backed by real, referenceable data. While we focus on life sciences, the same approach can apply to other areas like clinical research or treatment planning.

GenAI tools like _OpenAI_ and _Anthropic_ are great for surfacing general knowledge—but when users need _precise_, _up-to-date_, or _evidence-based_ answers, those models fall short. That’s where _LangChain_ and _MCP_-based solutions come in. They let LLMs pull from real data and choose the right tool for the job. In our case, we use MCP to drive that logic.

Ultimately, we want to give researchers not just answers, but supporting details—like experiment metadata and confidence scores—so they can better interpret results and plan next steps. By grounding GenAI output in real sources, we improve both explainability (why) and interpretability (how), making GenAI more useful and trustworthy in real research. On that ground we propose **Drug Evaluation and Discovery Agent** (i.e. DEDA) which addresses all the challenges mentioned above.

## Drug Evaluation and Discovery Agent (DeDa) tool workflow
<img width="601" height="170" alt="knowledge_graph drawio" src="https://github.com/user-attachments/assets/cb324c02-8c0d-4ecb-be6a-345cbc396865" />

The above diagram provides a high-level overview of how the tool works. Users can interact with the system in a chat interface to submit queries related to disease names, human disease targets, known drugs, and other disease- or drug-related topics.

For advanced users interested in protein structures to support novel drug design, the tool also provides references with detailed information on the target protein structure.

Currently, the system leverages OpenAI and Anthropic models to resolve queries against a `knowledge graph`. This knowledge graph is constructed from multiple open-source biomedical databases, ensuring comprehensive and reliable coverage of disease–target–drug relationships.   

## Open Source Biomedical Databases
For this work, we currently focus on five key open-source biomedical databases that provide complementary information useful across various stages of the drug discovery pipeline:

* European Bioinformatics Institute _EBI_
* Open Target 
* AlphaFold 
* Uniprotkb
* Research Collaboratory for Structural Bioinformatics _RCSB_
* Protein Data Bank (PDB)

These data sources offer a wide range of disease-related, genomic, protein-level, and structural information, all accessible through REST APIs. We've integrated them into our MCP framework to set the ground truth for LLM clients—making sure their responses are based on real, trustworthy data.

## Knowledge Graph using Biomedical Databases, Scope of our Work
| <img width="700" alt="overall architecture" src="https://github.com/user-attachments/assets/88f0331d-7c0c-41e0-962e-d94cc3f8d610" /> | This diagram shows the overall architecture.|
|---|---|


We leverage cross-reference keys obtained through REST calls to various open-source biomedical databases. These keys help us connect and align related data across sources, improving the consistency and reliability of the information we provide. While we currently support six data sources, community contributions are encouraged to expand this tool—connecting additional databases and building a more comprehensive knowledge graph that drug discovery researchers can use throughout different stages of their R&D pipeline.

It’s important to note that the structure of a knowledge graph can vary depending on the use case. For example, some researchers may be interested only in disease symptoms and approved drugs, without needing information about genes or chemical structures. In such cases, a single data source—like the Open Targets platform—may be sufficient, since its API provides detailed information on diseases, related symptoms, approved drugs, and supporting evidence.

However, the Open Targets API requires an ontology identifier for the disease of interest. To make this easier, we integrate the Ontology Lookup Service (OLS) provided by the European Bioinformatics Institute (EBI). This allows researchers to search for disease terms using simple keywords and retrieve the correct cross-referenced ontology ID (e.g. EFO_0000349). That ID can then be passed to the Open Targets API to look up disease-specific details—making the process simple and efficient for use cases focused on disease-to-drug exploration.

Beyond disease and drug relationships, our system also supports the structural biology perspective. We integrate resources such as the RCSB Protein Data Bank (PDB) and AlphaFold DB to provide access to experimentally determined and computationally predicted protein structures. This enables researchers to move seamlessly from identifying a disease target to retrieving its sequence, structural data, and even known co-crystallized ligands. By combining UniProt, PDB, and AlphaFold resources, the knowledge graph not only connects disease and drug data but also supports protein-structure–based analyses essential for rational drug design.


## Example Knowledge Graph JSON

Below is a sample output returned by the tool.  
This example shows how a disease (breast carcinoma) links to two targets (PIK3CA and MS4A1/CD20), including their association scores, biological details, genetic constraints, tractability, protein IDs, and known drugs.

```json
{
  "disease": {
    "id": "EFO_0000305",
    "name": "breast carcinoma",
    "description": "A carcinoma of the breast..."
  },
  "targets": [
    {
      "approved_symbol": "PIK3CA",
      "target_id": "ENSG00000121879",
      "description": [ "Key kinase in the PI3K/AKT pathway..." ],
      "score": 0.72,
      "target_details": {
        "biotype": "protein_coding",
        "functionDescriptions": [ "Catalytic subunit of PI3K..." ],
        "geneticConstraint": [
          { "constraintType": "syn", "exp": 184.7, "obs": 144, "oeLower": 0.98, "score": -0.3 },
          { "constraintType": "mis", "exp": 565.7, "obs": 191, "oeLower": 0.77, "score": 0.6 },
          { "constraintType": "lof", "exp": 66.4, "obs": 3,   "oeLower": 0.10, "score": 0.31 }
        ],
        "tractability": [
          { "modality": "SM", "label": "Approved Drug", "value": true },
          { "modality": "AB", "label": "UniProt loc high conf", "value": true },
          ...
        ],
        "proteinIds": [
          { "source": "uniprot_swissprot", "id": "P42336" },
          { "source": "ensembl_PRO", "id": "ENSP00000263967" }
        ],
        "knownDrugs": {
          "count": 3,
          "rows": [
            { "drugId": "CHEMBL3545068", "name": "Alpelisib", "drugType": "Small molecule", "phase": "Approved" },
            { "drugId": "CHEMBL2017974", "name": "Idelalisib", "drugType": "Small molecule", "phase": "Approved" },
            { "drugId": "CHEMBL592445",  "name": "Buparlisib", "drugType": "Small molecule", "phase": "Clinical" }
          ]
        }
      }
    },
    {
      "approved_symbol": "MS4A1",
      "target_id": "ENSG00000156738",
      "description": [ "CD20, a B-lymphocyte surface molecule..." ],
      "score": 0.64,
      "target_details": {
        "biotype": "protein_coding",
        "functionDescriptions": [ "B-cell surface protein; major target of monoclonal antibodies." ],
        "geneticConstraint": [
          { "constraintType": "syn", "exp": 120.1, "obs": 118, "oeLower": 1.02, "score": -0.2 },
          { "constraintType": "mis", "exp": 315.3, "obs": 280, "oeLower": 0.85, "score": 0.4 },
          { "constraintType": "lof", "exp": 20.4,  "obs": 2,   "oeLower": 0.12, "score": 0.2 }
        ],
        "tractability": [
          { "modality": "AB", "label": "Approved Drug", "value": true },
          { "modality": "AB", "label": "Human Protein Atlas loc", "value": true }
        ],
        "proteinIds": [
          { "source": "uniprot_swissprot", "id": "P11836" },
          { "source": "ensembl_PRO", "id": "ENSP00000311171" }
        ],
        "knownDrugs": {
          "count": 2,
          "rows": [
            { "drugId": "CHEMBL1201587", "name": "Rituximab", "drugType": "Antibody", "phase": "Approved" },
            { "drugId": "CHEMBL1743088", "name": "Obinutuzumab", "drugType": "Antibody", "phase": "Approved" }
          ]
        }
      }
    }
  ]
}
```
> ⚙️ **Note:** The JSON above is generated from **EBI (Ontology Lookup Service)** and **OpenTargets**.  
### ✅ Next Step: Structural Data

The **SwissProt cross-reference (`uniprot_swissprot`)** is particularly important:

-  Used to query **UniProt** for protein sequences and functional annotations  
-  Linked to **PDB (RCSB)** for experimentally resolved protein structures  
-  Linked to **AlphaFold DB** for predicted 3D structures  

This means the returned JSON can be **enriched in the next step** with structural and sequence-level data.  

---

**Workflow Extension:**

- Disease → Target → Drugs (as shown in JSON)  
- **+ UniProt** → sequence, domains, functional metadata  
- **+ PDB** → experimental structures with ligands  
- **+ AlphaFold** → predicted structures for unresolved proteins  

---

### 🤖 Agentic AI Workflow

1. **Disease resolution**  
   The Agentic AI first resolves the **disease name from the user query** into a valid ontology identifier (**EFO ID**) using the **EBI Ontology Lookup Service (OLS)**.  
   - Example: `"breast cancer"` → `EFO_0000305`  

2. **Knowledge graph construction**  
   The EFO ID is passed to **OpenTargets**, which returns associated **targets, genetic constraints, tractability, protein IDs, and known drugs** — generating the JSON shown above.  

3. **Structural data enrichment**  
   Using the `uniprot_swissprot` cross-reference, the graph is enriched with:  
   - 🔗 **UniProt** (sequence + annotations)  
   - 🧬 **PDB (RCSB)** (experimental structures + ligands)  
   - 🔮 **AlphaFold DB** (predicted 3D structures)  

4. **Agentic reasoning**  
   Finally, the Agentic AI operates on this **enriched knowledge graph**, enabling queries that seamlessly connect:  
   - Disease ↔ Targets  
   - Targets ↔ Drugs  
   - Targets ↔ Protein Sequences  
   - Targets ↔ Protein Structures  



## Final Remark
By combining disease ontologies, target discovery platforms, protein sequence databases, and structural biology resources such as RCSB PDB and AlphaFold DB, our tool provides a unified knowledge graph for drug discovery research. This integration enables researchers to move fluidly from disease terms to molecular targets, from targets to protein sequences and structures, and finally to drugs and ligands.

The result is a flexible, extensible platform that can support a wide range of R&D workflows—from simple disease-to-drug lookups to advanced protein-structure–based design strategies. This is particularly valuable in **monoclonal antibody (mAb)** research, where identifying and characterizing antigen targets, analyzing protein epitopes, and studying structural interactions are critical steps in antibody design and optimization.

With community contributions and the addition of more open-source biomedical data sources, the tool has the potential to grow into a comprehensive assistant for drug discovery researchers, supporting both small-molecule and biologics pipelines.
