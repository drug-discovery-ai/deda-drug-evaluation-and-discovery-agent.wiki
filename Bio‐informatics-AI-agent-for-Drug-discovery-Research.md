## Motivation and Background
The primary motivation behind this work is to _reduce_ hallucinations in GenAI-generated responses when exploring information related to `drug discovery`. We chose drug discovery as our initial use case because it exemplifies a field where _accuracy_, _traceability_, and _data provenance_ are paramount. Researchers in this domain rely on _verifiable_ evidence to make critical decisions across multiple stages of the R&D pipeline. To address this need, our system functions as a Model Context Protocol (MCP) server that grounds large language model (LLM) outputs in _trusted_, _open-source_ biomedical databases. This ensures that every response is possibly traceable to reliable source(s). While our current implementation is focused on life sciences, the architecture is flexible and can be applied to any domain where reference-backed responses are essential—such as _clinical research_, _treatment planning_, or _regulatory review_.

As GenAI platforms like _OpenAI_ and _Anthropic_ continue to advance, they are increasingly used to accelerate scientific discovery. These models are trained on vast and diverse datasets, making them excellent tools for surfacing general knowledge. However, their limitations become apparent when users need _precise_, _up-to-date_, or _evidence-supported_ data. In high-stakes domains like drug development, speculative or outdated information can lead to wasted resources or misinformed decisions. That’s where _LangChain_ and _MCP_-based solutions come in. By pulling in data from real sources and allowing LLMs to choose the right tool based on the context of the question, these frameworks help improve both the accuracy and trustworthiness of the answers. For our implementation, we specifically use _MCP_ to power this workflow.

Ultimately, our goal is to equip drug discovery researchers with _reliable_, _up-to-date_, and _evidence-based_ information that supports decision-making across the entire research pipeline. The system is designed to surface not just raw facts, but also contextual metadata—such as experimental details and confidence _scores_—so researchers can quickly evaluate findings and strategically plan the next round of experiments. By grounding GenAI outputs in traceable sources, we aim to improve both the _explainability_ (why a particular answer was given) and _interpretability_ (how the answer was derived) of LLM-driven tools. This combination of GenAI flexibility with factual rigor creates a more _transparent_, _dependable_, and _efficient_ decision-support system for scientific research.

## Open Source Biomedical Databases
For this work, we currently focus on five key open-source biomedical databases that provide complementary information useful across various stages of the drug discovery pipeline:

* European Bioinformatics Institute Database (https://www.ebi.ac.uk/)
* Open Target GraphQL Database (https://platform-docs.opentargets.org/)
* mygene.info (https://mygene.info/)
* uniprotkb Database (https://www.uniprot.org/)
* Research Collaboratory for Structural Bioinformatics _RCSB_ (https://www.rcsb.org/)

These data sources offer a diverse range of disease-related, genomic, proteomic, and structural information that can be accessed via REST API, and integrated into our MCP framework to ground GenAI outputs in factual, domain-specific evidence.

## Knowledge Graph using Biomedical Databases 

## Knowledge Graph for LLM Client
The following graph shows how the MCP server–client interaction can help drug discovery researchers by reducing `LLM hallucinations`.
<img width="800" height="800" alt="Enhanced relational grpah bioinformatics drawio (1)" src="https://github.com/user-attachments/assets/b64767c9-43b4-4d85-80bb-dfcbd6911d91" />
