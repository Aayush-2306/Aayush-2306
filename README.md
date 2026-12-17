<!-- Header: header-light.svg and header-dark.svg live in this repo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./header-dark.svg" />
    <img src="./header-light.svg" width="820" alt="Aayush Meghal. Secure systems, applied AI, post-quantum cryptography." />
  </picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aayushmeghal/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:meghalaayush@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

## About Me

I'm a final-year engineering student pursuing a B.E. in Electronics & Telecommunication at **Pune Institute of Computer Technology (PICT)**, graduating in 2027. I build **secure, reliable systems for finance and enterprise**: offline payments, post-quantum encryption and agentic AI pipelines.

- Co-designed **A-SPARSH**, an offline Digital Rupee system that **won RBI HaRBInger 2025**, the Reserve Bank of India's global hackathon, taking the Offline CBDC track and a ₹45 lakh prize
- Built an **agentic AI pipeline** that turns long, unstructured engineering documents into structured records for an enterprise platform

---

## Highlights

<table>
  <tr>
    <td align="center" width="25%"><a href="https://www.rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=62590"><b>Winner</b></a><br/><sub>RBI HaRBInger 2025<br/>Offline CBDC track · ₹45 lakh prize</sub></td>
    <td align="center" width="25%"><b>Top 24</b><br/><sub>Technology Infusion Grand Challenge 2025<br/>La Trobe University grant</sub></td>
    <td align="center" width="25%"><b>National Finalist</b><br/><sub>Smart India Hackathon 2024</sub></td>
    <td align="center" width="25%"><b>Winner ×2</b><br/><sub>Impetus, InC '25 & '26<br/>PICT international project competition</sub></td>
  </tr>
</table>

---

## Experience

**Agentic AI Intern** · *Summer 2026*

- Built an **agentic AI ingestion pipeline** that converts unstructured requirements PDFs into structured records in an enterprise platform, replacing manual data entry
- Designed the extraction and data-mapping layer for **text, tables and figures** using LLMs, OCR and vision models, handling long documents with dense tables and figures
- Kept per-page processing time **near-constant** regardless of document length or complexity, so the pipeline scales predictably
- Planned **phased delivery** (digital PDFs, then scanned documents, then handwritten files) so each phase shipped usable results
- Exposed the pipeline as an agent through **MCP and FastAPI** and integrated it into a multi-agent orchestration system

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Azure%20OpenAI-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" />
  <img src="https://img.shields.io/badge/MCP-111827?style=flat-square" />
  <img src="https://img.shields.io/badge/OCR%20%26%20Vision-6D28D9?style=flat-square" />
</p>

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>A-SPARSH</h3>
      <sub><b>RBI HaRBInger 2025 Winner, Offline CBDC track · Patent pending · <a href="https://www.rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=62590">RBI announcement</a></b></sub>
      <p>Fully offline Digital Rupee (CBDC) payments for low-cost Android phones in low-connectivity regions.</p>
      <ul>
        <li>Software-only secure element using <b>white-box cryptography</b> to protect signing keys without dedicated hardware</li>
        <li><b>Ed25519</b>-signed transactions with double-spend and replay-attack prevention</li>
        <li>Transport-agnostic <b>BLE / NFC / QR</b> layer that reconciles with the central ledger once back online</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/White--Box%20Crypto-1F2937?style=flat-square" />
        <img src="https://img.shields.io/badge/Ed25519-4B5563?style=flat-square" />
        <img src="https://img.shields.io/badge/BLE%20%7C%20NFC%20%7C%20QR-0EA5E9?style=flat-square" />
        <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Aayush-2306/pq-vault">PQ-Vault</a></h3>
      <sub><b>Post-quantum privacy gateway</b></sub>
      <p>Drop-in async Redis-protocol proxy that finds PII on write and allows, redacts or encrypts it per key, with no app code changes.</p>
      <ul>
        <li>Detects Aadhaar, PAN, card numbers, emails and phone numbers</li>
        <li>Envelope encryption: per-person keys wrapped with <b>ML-KEM-768</b> + HKDF + AES-256-GCM, plus role-based reads</li>
        <li>Crypto-shredding for one-command right-to-erasure; <b>TLS 1.3 hybrid X25519MLKEM768</b> at just ~0.13 ms extra per handshake</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
        <img src="https://img.shields.io/badge/Tokio-1F2937?style=flat-square" />
        <img src="https://img.shields.io/badge/ML--KEM-6D28D9?style=flat-square" />
        <img src="https://img.shields.io/badge/rustls-B7410E?style=flat-square" />
        <img src="https://img.shields.io/badge/Redis%20protocol-DC382D?style=flat-square&logo=redis&logoColor=white" />
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Aayush-2306/TraceHost">TraceHost</a></h3>
      <sub><b>Smart India Hackathon 2024 National Finalist · with Madhya Pradesh Police</b></sub>
      <p>Traces the real hosting providers behind suspicious websites. WHOIS, DNS, Shodan and threat-intel lookups feed an investigator dashboard with risk-scored PDF reports. Requirements were defined with senior police officials.</p>
      <p>
        <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" />
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
        <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" />
        <img src="https://img.shields.io/badge/Shodan-B80000?style=flat-square&logo=shodan&logoColor=white" />
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>AlertMate</h3>
      <sub><b>TIGC 2025 Top 24 Globally · La Trobe University grant</b></sub>
      <p>Women's safety app with real-time location sharing, journey tracking and anomaly detection that triggers SOS alerts automatically.</p>
      <p>
        <img src="https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" />
        <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
      </p>
    </td>
  </tr>
</table>

<details>
<summary><b>More builds</b></summary>
<br/>

- **[NarcoTrace](https://github.com/Aayush-2306/NarcoTrace)**: traces narcotics networks from shipment manifests using Transformer models, with a React dashboard and Telegram alerts *(Django · React · Hugging Face)*
- **[NeuroLex](https://github.com/Aayush-2306/NeuroLex)**: AI term-sheet analyzer that extracts deal terms with Gemini and validates them with RAG *(Next.js · Django REST · Gemini)*

</details>

---

## Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,python,rust,js,fastapi,nodejs,nextjs,react,azure,git,github,vscode&perline=6" alt="Tech stack" />
</p>

| | |
|---|---|
| **Languages** | C++ · Python · Rust · JavaScript · SQL |
| **AI & Data** | Agentic AI · Multi-agent systems · Azure OpenAI · MCP · OCR & vision pipelines · Structured data extraction |
| **Security** | Post-quantum crypto (ML-KEM) · TLS 1.3 · White-box cryptography · Ed25519 · Threat modelling |
| **Backend & Systems** | FastAPI · Tokio · Node.js · REST APIs · Offline-first architecture · BLE / NFC / QR |

---

<p align="center">
  <i>Secure by design, reliable by default.</i>
</p>