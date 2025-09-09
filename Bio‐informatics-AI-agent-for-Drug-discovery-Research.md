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
We leverage cross-reference keys obtained through REST calls to various open-source biomedical databases. These keys help us connect and align related data across sources, improving the consistency and reliability of the information we provide. While we currently support five data sources, community contributions are encouraged to expand this tool—connecting additional databases and building a more comprehensive knowledge graph that drug discovery researchers can use throughout different stages of their R&D pipeline.

It’s important to note that the structure of a knowledge graph can vary depending on the use case. For example, some researchers may be interested only in disease symptoms and approved drugs, without needing information about genes or chemical structures. In such cases, a single data source—like the Open Targets platform—may be sufficient, since its API provides detailed information on diseases, related symptoms, approved drugs, and supporting evidence.

However, the Open Targets API requires an ontology identifier for the disease of interest. To make this easier, we integrate the Ontology Lookup Service (OLS) provided by the European Bioinformatics Institute (EBI). This allows researchers to search for disease terms using simple keywords and retrieve the correct cross-referenced ontology ID (e.g. EFO_0000349). That ID can then be passed to the Open Targets API to look up disease-specific details—making the process simple and efficient for use cases focused on disease-to-drug exploration.

Beyond disease and drug relationships, our system also supports the structural biology perspective. We integrate resources such as the RCSB Protein Data Bank (PDB) and AlphaFold DB to provide access to experimentally determined and computationally predicted protein structures. This enables researchers to move seamlessly from identifying a disease target to retrieving its sequence, structural data, and even known co-crystallized ligands. By combining UniProt, PDB, and AlphaFold resources, the knowledge graph not only connects disease and drug data but also supports protein-structure–based analyses essential for rational drug design.


## Knowledge Graph for LLM Client
The following graph shows how the MCP server–client interaction can help drug discovery researchers by reducing `LLM hallucinations`.
<img width="800" height="800" alt="Enhanced relational grpah bioinformatics drawio (1)" src="https://github.com/user-attachments/assets/b64767c9-43b4-4d85-80bb-dfcbd6911d91" />

## Example Knowledge Graph JSON

Below is a sample output returned by the tool.  
This example shows how a disease (breast carcinoma) links to two targets (PIK3CA and MS4A1), including their biological details, tractability, protein IDs, and known drugs.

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
      "description": [ "Key kinase..." ],
      "target_details": {
        "biotype": "protein_coding",
        "functionDescriptions": [ "Catalytic subunit..." ],
        "tractability": [ ... ],
        "proteinIds": [ ... ],
        "knownDrugs": {
          "count": 3,
          "rows": [
            { "drugId": "CHEMBL3545068", "name": "Alpelisib", "drugType": "Small molecule", "phase": "Approved" },
            ...
          ]
        }
      }
    },
    {
      "approved_symbol": "MS4A1",
      "target_id": "ENSG00000156738",
      "description": [ "CD20, a B-lymphocyte surface molecule..." ],
      "target_details": {
        "biotype": "protein_coding",
        "functionDescriptions": [ "B-cell surface protein..." ],
        "tractability": [ ... ],
        "proteinIds": [ ... ],
        "knownDrugs": {
          "count": 2,
          "rows": [
            { "drugId": "CHEMBL1201587", "name": "Rituximab", "drugType": "Antibody", "phase": "Approved" },
            ...
          ]
        }
      }
    }
  ]
}
```

## Final Remark
By combining disease ontologies, target discovery platforms, protein sequence databases, and structural biology resources such as RCSB PDB and AlphaFold DB, our tool provides a unified knowledge graph for drug discovery research. This integration enables researchers to move fluidly from disease terms to molecular targets, from targets to protein sequences and structures, and finally to drugs and ligands.

The result is a flexible, extensible platform that can support a wide range of R&D workflows—from simple disease-to-drug lookups to advanced protein-structure–based design strategies. This is particularly valuable in **monoclonal antibody (mAb)** research, where identifying and characterizing antigen targets, analyzing protein epitopes, and studying structural interactions are critical steps in antibody design and optimization.

With community contributions and the addition of more open-source biomedical data sources, the tool has the potential to grow into a comprehensive assistant for drug discovery researchers, supporting both small-molecule and biologics pipelines.
