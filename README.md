# Legal Assistant IA: Automated Generator for Colombian Protective Actions (Acciones de Tutela) ⚖️🤖

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Gemini](https://img.shields.io/badge/Powered%20by-Gemini%202.0%20Flash-orange.svg?style=flat-square&logo=google&logoColor=white)](https://ai.google.dev/)
[![Google Colab](https://img.shields.io/badge/Environment-Google%20Colab-yellow.svg?style=flat-square&logo=googlecolab&logoColor=white)](https://colab.research.google.com/)
[![Language](https://img.shields.io/badge/Language-Spanish%20/%20English-green.svg?style=flat-square)](#) 

An interactive, Python-based prototype deployed in Google Colab that automates the generation of legally sound Colombian legal protection documents (*Acciones de Tutela*) using Google’s **Gemini 2.0 Flash** model via API.

---

## 📌 Project Overview / Descripción General

### English
This project optimizes the drafting of legal documents within the Colombian judicial framework. Traditionally, this task demands significant time from legal professionals. By integrating GenAI, this functional prototype emulates a Constitutional Law expert to draft *Acciones de Tutela* efficiently based on structured user inputs.

### Español
Este proyecto surge de la necesidad de optimizar la redacción de documentos legales en el ámbito judicial colombiano. Mediante la integración de Inteligencia Artificial Generativa, se desarrolló un prototipo funcional que emula el criterio de un abogado experto en Derecho Constitucional Colombiano para generar de forma eficiente Acciones de Tutela estructuradas a partir de los datos del usuario.

---

## 🚀 System Architecture & Features

The assistant utilizes a clean layered architecture designed for speed, cost-efficiency, and standard security practices:

*   **Interactive UI:** Implemented using Google Colab forms (`#@param`) for structured, user-friendly data entry (Plaintiff, Defendant, and Facts).
*   **Resilient Business Logic (Python):** Contains custom prompt construction and a native handling strategy for API rate limits through a custom `generate_with_retry` function to catch `Quota Exceeded` exceptions from Google AI Studio.
*   **Security Integration:** Leverages `google.colab.userdata` to securely handle `GEMINI_API_KEY` configurations, avoiding credential exposure in source code.
*   **Two-Phase AI Interaction:** The model does not just blindly output text; it performs a preliminary critical analysis suggesting improvements to strengthen the user's arguments before rendering the final document.

---

## 📊 Data Flow / Flujo de Datos

[ User Facts Input ] ──> [ Gemini 2.0 Flash Analysis ] ──> [ Argumentative Suggestions ] ──> [ Complete Formal Document ] ──> [ Final Generation Code ] ──> [ User Validation ]

---

## 🛠️ How to Use / Protocolo de Uso

1.  **Environment Setup:** Open the notebook in Google Colab and run the initialization cells to import core libraries.
2.  **API Configuration:** Create a valid API key at Google AI Studio and store it in your Colab environment under "Secrets" with the key name `GEMINI_API_KEY`.
3.  **Data Input:** Fill out the parameterized fields with the case specifics.
4.  **Review & Export:** Review the critical feedback, approve the generation, and copy/export the legally formatted document.

---

## 🔮 Future Work / Trabajo Futuro

*   **RAG System Integration:** Connecting a vector database populated with updated Colombian jurisprudence to supply grounding contexts for advanced cases.
*   **Database Management:** Implementation of scalable relational or non-relational storage for document traceability and tracking.
*   **Expanded Legal Catalogue:** Scaled capabilities to auto-generate other essential legal protection mechanisms, such as *Derechos de Petición* and trial statements.

---

## 👤 Author
*   **Juan José Lopez Correa** - *AI Data Analyst & Aspiring Data Scientist* - [LinkedIn](https://www.linkedin.com/in/juan-jose-lopez-correa-43898b284/)
*   Developed as a final evaluation project for the Machine Learning Certification by **Cymetria / Estud-IA & Alcaldía de Medellín**
