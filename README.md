# 🌟 Awesome Multimodal RAG & DocVQA

A curated list of the latest advancements, papers, tools, and datasets for **Multimodal Retrieval-Augmented Generation (RAG)** and **Document Visual Question Answering (DocVQA)**. 

This repository tracks the evolution of document understanding—from simple single-page extraction to complex multi-vector retrieval and cross-document reasoning.

---

## 📈 The Evolution of DocVQA
The DocVQA landscape is rapidly shifting to handle real-world complexity. This progression is driven by the need for **Long Context** handling and **Reasoning Complexity**:

1.  **Single Page**: Focused on **Evidence Localization** (finding specific data points in one image).
2.  **Single Doc, Multi-Page**: Often called **"Closed-Domain"**. Tasks involve **"Needle-in-a-Haystack"** retrieval or **Multi-hop reasoning** within a single long document (e.g., a 50-page report).
3.  **Multi-Doc, Multi-Page**: The **"Open-Domain"** frontier. Systems must perform **Cross-Document Reasoning**, synthesizing evidence scattered across a vast pool of unrelated documents.

---

## 📚 Table of Contents

* [1. ColPali-based Multimodal RAG](#1-colpali-based-multimodal-rag)
  * [1-1. ColPali-based Approaches](#1-1-colpali-based-approaches)
  * [1-2. Agentic Approaches](#1-2-agentic-approaches)
* [2. Other VLM-based Multimodal RAG](#2-other-vlm-based-multimodal-rag)
* [3. DocVQA Datasets](#3-docvqa-datasets)
  * [3-1. Single Doc, Single Page](#3-1-single-doc-single-page)
  * [3-2. Single Doc, Multi Page](#3-2-single-doc-multi-page)
  * [3-3. Multi Doc, Multi Page (Open-Domain)](#3-3-multi-doc-multi-page-open-domain)
* [Contributing](#-contributing)
* [License](#-license)

---

## 1. ColPali-based Multimodal RAG

### 1-1. ColPali-based Approaches

* **M3DocRAG**: Multi-modal Retrieval is What You Need for Multi-page Multi-document Understanding
  * A benchmark and framework for evaluating open-domain DocVQA over 3,000+ PDF documents with 40,000+ pages.
  * ⏰ _2024-11_
* **MoLoRAG**: [Description to be added]
  * ⏰ _TBD_
* **SimpleDoc**: [Description to be added]
  * ⏰ _TBD_

### 1-2. Agentic Approaches

* **MDocAgent**: [Description to be added]
  * ⏰ _TBD_
* **DocAgent**: [Description to be added]
  * ⏰ _TBD_
* **DocLens**: [Description to be added]
  * ⏰ _TBD_

---

## 2. Other VLM-based Multimodal RAG

* **VDocRAG**: [Description to be added]
* **OpenDocVQA**: [Description to be added]

---

## 3. DocVQA Datasets

### 3-1. Single Doc, Single Page
*Focus: Evidence Localization within a single image/page.*

* **DocVQA (Original)**: The foundational dataset for visual question answering on document images.
* [More content to be added]

### 3-2. Single Doc, Multi Page
*Focus: "Needle-in-a-Haystack" and Multi-hop reasoning within a closed-domain document.*

* **MP-DocVQA**: Multi-page DocVQA, requiring models to process multiple pages to find the correct answer.
* [More content to be added]

### 3-3. Multi Doc, Multi Page (Open-Domain)
*Focus: The current frontier. Cross-document reasoning and retrieval from massive, heterogeneous document pools.*

* **M3DocRAG**: 
  * Features 3,000+ PDF documents and 40,000+ pages. Tests the ability to retrieve and reason across vast multimodal contexts.
  * ⏰ _2024-11_
* **Document Haystacks**: Vision-Language Reasoning Over Piles of 1000+ Documents
  * A dataset specifically designed for mRAG, derived from DocVQA and InfographicVQA. Includes 300 evaluation and 3,000 training questions.
  * ⏰ _2024-12_
* **OpenDocVQA**: [Description to be added]

---

## 🤝 Contributing

Contributions are welcome! Please submit a pull request or open an issue to add new papers, datasets, tools, or corrections.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

Thanks to the research community for advancing Multimodal RAG and DocVQA. If you find this repository useful, please consider starring it!
