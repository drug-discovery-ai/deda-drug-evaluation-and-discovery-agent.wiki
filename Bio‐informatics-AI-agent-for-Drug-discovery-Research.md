## Motivation and Background
Our goal is to reduce hallucinations in GenAI-generated responses when exploring information related to drug discovery. We chose this field because it demands _accuracy_, _traceability_, and _reliable_ resources. Researchers depend on solid, verifiable data to make decisions throughout the R&D process.

To address this, we built a system powered by Model Context Protocol (MCP) that connects LLMs to trusted, open-source biomedical databases. This ensures answers are backed by real, referenceable data. While we focus on life sciences, the same approach can apply to other areas like clinical research or treatment planning.

GenAI tools like _OpenAI_ and _Anthropic_ are great for surfacing general knowledge—but when users need _precise_, _up-to-date_, or _evidence-based_ answers, those models fall short. That’s where _LangChain_ and _MCP_-based solutions come in. They let LLMs pull from real data and choose the right tool for the job. In our case, we use MCP to drive that logic.

Ultimately, we want to give researchers not just answers, but supporting details—like experiment metadata and confidence scores—so they can better interpret results and plan next steps. By grounding GenAI output in real sources, we improve both explainability (why) and interpretability (how), making GenAI more useful and trustworthy in real research.

## Open Source Biomedical Databases
For this work, we currently focus on five key open-source biomedical databases that provide complementary information useful across various stages of the drug discovery pipeline:

* European Bioinformatics Institute Database (https://www.ebi.ac.uk/)
* Open Target GraphQL Database (https://platform-docs.opentargets.org/)
* mygene.info (https://mygene.info/)
* uniprotkb Database (https://www.uniprot.org/)
* Research Collaboratory for Structural Bioinformatics _RCSB_ (https://www.rcsb.org/)

These data sources offer a wide range of disease-related, genomic, protein-level, and structural information, all accessible through REST APIs. We've integrated them into our MCP framework to set the ground truth for LLM clients—making sure their responses are based on real, trustworthy data.

## Knowledge Graph using Biomedical Databases 

## Knowledge Graph for LLM Client
The following graph shows how the MCP server–client interaction can help drug discovery researchers by reducing `LLM hallucinations`.
<img width="800" height="800" alt="Enhanced relational grpah bioinformatics drawio (1)" src="https://github.com/user-attachments/assets/b64767c9-43b4-4d85-80bb-dfcbd6911d91" />
