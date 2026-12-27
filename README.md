<div align="center">
<img src="image/logo.png" width="240" alt="goSemantically logo">

# goSemantically
### Human-machine semantic intelligence for biomedical publishing

**Flagship research program · NSF-supported semantic biomedical content authoring**

[Bukhari Lab](https://github.com/bukharilab) · [Research](https://bukharilab.org/) · [AI-ready data foundations](https://github.com/bukharilab/AI-Ready-Data)
</div>

## Why semantics matter
Biomedical information is often human-readable but difficult for software to interpret. Our research develops ontology-guided annotation and structured publication workflows, integrating automated recommendations with expert knowledge. goSemantically is the decentralized Google Docs implementation; the broader Semantically research program includes expert recommendation and knowledge graph methods.

```mermaid
flowchart LR
 A[Biomedical text] --> B[Ontology-linked concepts]
 B --> C[Personalized expert input]
 C --> D[Structured publication]
 D --> E[HTML and JSON-LD]
 E --> F[Context-aware discovery]
 classDef teal fill:#d9f1ee,stroke:#087d80,color:#12313c;
 class B,C,D teal;
```

## Selected publications across the research program

| Year | Paper |
|---:|---|
| 2024 | [A socio-technical approach to trustworthy semantic biomedical content generation and sharing](https://doi.org/10.1016/j.ins.2024.120441) — Information Sciences |
| 2023 | [A Decentralized Environment for Biomedical Semantic Content Authoring and Publishing](https://doi.org/10.1007/978-3-031-25380-5_6) — ICWE Workshops |
| 2023 | [Personalized Semantic Annotation Recommendations on Biomedical Content](https://scholar.google.com/scholar?q=Personalized+Semantic+Annotation+Recommendations+on+Biomedical+Content) — HEALTHINF |
| 2023 | [Enhancing Biomedical Semantic Annotations through a Knowledge Graph-Based Approach](https://scholar.google.com/scholar?q=Enhancing+Biomedical+Semantic+Annotations+through+a+Knowledge+Graph-Based+Approach) — FLAIRS |
| 2022 | [Proficient Annotation Recommendation in a Biomedical Content Authoring Environment](https://scholar.google.com/scholar?q=Proficient+Annotation+Recommendation+in+a+Biomedical+Content+Authoring+Environment) — KGSWC |
| 2022 | [Biomedical scholarly article editing and sharing using holistic semantic uplifting approach](https://scholar.google.com/scholar?q=Biomedical+scholarly+article+editing+and+sharing+using+holistic+semantic+uplifting+approach) — FLAIRS |
| 2022 | [A Sociotechnical Framework for Semantic Biomedical Content Authoring and Publishing](https://scholar.google.com/scholar?q=A+Sociotechnical+Framework+for+Semantic+Biomedical+Content+Authoring+and+Publishing) — FLAIRS |
| 2021 | [Semantically: A Framework for Structured Biomedical Content Authoring and Publishing](https://ceur-ws.org/Vol-2980/paper367.pdf) — ISWC |

[KG4Bio: knowledge representation for content authoring](https://github.com/bukharilab/KG4BioMedCntnAuthoring). Original installation instructions and screenshots are preserved below; historical dependencies have not been retested.

---


# goSemantically Information Reterivial Solution

The portable document format (PDF) is currently one of the most popular formats for offline sharing biomedical information. Recently, HTML-based formats for web-first biomedical information sharing have gained popularity. However, machine-interpretable information is required by literature search engines, such as Google Scholar, to index articles in a context-aware manner for accurate biomedical literature searches. The lack of technological infrastructure to add machine-interpretable metadata to expanding biomedical information, on the other hand, renders them unreachable to search engines. Therefore, we developed a portable technical infrastructure (goSemantically) and packaged it as a Google Docs add-ons. The “goSemantically” assists authors in adding machine-interpretable metadata at the terminology and document structural levels While authoring biomedical content. The “goSemantically” leverages the NCBO Bioportal resources and introduces a mechanism to annotate biomedical information with relevant machine-interpretable metadata (semantic vocabularies). The “goSemantically” also acquires schema.org meta tags designed for search engine optimization and tailored to accommodate biomedical information. Thus, individual authors can conveniently author and publish biomedical content in a truly decentralized fashion. Users can also export and host content with relevant machine-interpretable metadata (semantic vocabularies) in interoperable formats such as HTML and JSON-LD.


## 🛠 Technologies
Javascript, HTML, CSS, bootstrap, jquery


## Authors

- [Dr.Syed Ahmad Chan Bukhari](https://www.stjohns.edu/academics/faculty/syed-ahmad-chan-bukhari)
- [Asim Abbas](https://www.linkedin.com/in/asim-abbas-b2891ab8/)
- [Steve Mbouadeu](https://www.linkedin.com/in/stevembouadeu/)
- [Fazel Keshtkar](https://www.stjohns.edu/academics/faculty/fazel-keshtkar)

| Authors | Title | Paper Link | Year |
| --- | --- | --- | --- |
| Asim Abbas et al. | A Decentralized Environment for Biomedical Semantic Content Authoring and Publishing | [Paper Link](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=gNtO-mYAAAAJ&sortby=pubdate&citation_for_view=gNtO-mYAAAAJ:4DMP91E08xMC) | 2023 |
| Asim Abbas et al. | Biomedical scholarly article editing and sharing using holistic semantic uplifting approach | [Paper Link](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=gNtO-mYAAAAJ&sortby=pubdate&citation_for_view=gNtO-mYAAAAJ:Zph67rFs4hoC) | 2022 |


## Installation and Deployment

Install the goSemantically adds-on in your Google Docs enviroment

```bash
  1. download the the project files from github
  2. Open new document in Google Docs
  3. In the Menu bar of Google Docs click on Extensions menu
  4. Select Apps Script
  5. Create two files with the name 'main.gs' and 'sidebar.html'
  6. Copy the code from downloaded 'main.gs' and 'sidebar.html' then past
  7. Click on Run button in the menu bar to run the code
  8. After sucessful run of the code click on Deployment
  9. Come back to the Google document you will see the 'Semantically' button in the menu bar
  10. Click 'Semantically', finally the application will run
```
    
## Screenshots

![App Screenshot](image/demo.png)


## Project Logo
![Logo](image/logo.png)

## Research project page

[![Hugging Face](https://img.shields.io/badge/Hugging_Face-Project_page-efc04b?style=for-the-badge&logo=huggingface)](https://huggingface.co/spaces/BukhariLab/goSemantically) [Bukhari Lab Research Atlas](https://huggingface.co/spaces/BukhariLab/ResearchAtlas) · [Lab portfolio](https://github.com/bukharilab)

**Trustworthy AI by Design — from data to deployment and beyond.**

This public project documents a socio-technical approach to democratizing biomedical content authoring and sharing through collective expertise, semantic representation and collaborative publishing.

## Explore this research

<a href="https://huggingface.co/spaces/BukhariLab/goSemantically"><img src="https://github.com/bukharilab/gosemantically/raw/refs/heads/main/image/logo.png" width="250" alt="goSemantically project identity"></a>

[![Hugging Face project](https://img.shields.io/badge/Hugging_Face-Project-DBA238?style=flat&logo=huggingface&logoColor=white)](https://huggingface.co/spaces/BukhariLab/goSemantically) [![Research Atlas](https://img.shields.io/badge/Research-Atlas-1D6670?style=flat&logo=huggingface&logoColor=white)](https://huggingface.co/spaces/BukhariLab/ResearchAtlas)

- [![YouTube](https://img.shields.io/badge/Watch-YouTube-BB2020?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=HlaESFEKpdA) [Semantically: web framework for structured biomedical publishing](https://www.youtube.com/watch?v=HlaESFEKpdA)
- [![YouTube](https://img.shields.io/badge/Watch-YouTube-BB2020?style=flat&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=mfSvVKZRD_I) [Semantically: teaser](https://www.youtube.com/watch?v=mfSvVKZRD_I)
