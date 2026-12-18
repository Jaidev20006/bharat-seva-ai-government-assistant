# Bharat Seva AI Government Assistant

**A showcase of a local-first, multilingual government-services information assistant.**

> **Showcase only.** This repository contains project documentation and an original architecture illustration only. It excludes application source code, dependency files, a runnable build, API credentials, private configuration, datasets, and the 51-record knowledge corpus. No LICENSE file is included; this showcase grants no license to the private implementation or third-party materials. Bharat Seva is an independent prototype and is not affiliated with or endorsed by any government agency.

## Project overview

Bharat Seva explores how a conversational interface can help people find and understand information about public services. The V12 prototype pairs a browser interface with a Python API and retrieval-augmented generation (RAG), using linked source material to keep responses grounded in the configured knowledge base.

The public showcase is intentionally separate from the private implementation. Cloning this documentation repository does not install or run the application.

## Problem statement

Information about government services is distributed across many portals and documents. People may need to search several sources to understand a process, required documents, or where to continue. Bharat Seva is an exploration of a more accessible, conversational way to discover service information while directing users back to official portals.

## Objectives

- Make service guidance easier to discover through a conversational interface.
- Present relevant source references alongside information.
- Support multiple Indian languages while being clear about translation limits.
- Help users navigate to official service portals.
- Favor source-based responses or clarification when the available evidence is insufficient.

## Features and capabilities

- Conversational search over a configured public-service knowledge corpus.
- Source-linked answers and evidence excerpts, with offline/source-based fallback behavior.
- Lexical retrieval and optional vector retrieval for finding relevant passages.
- Optional AI-assisted response generation and translation.
- Multiple bounded assistant workflows for routing, retrieval, and evidence review.
- Language selection and language-aware handling for nine supported languages.
- Service discovery, official portal links, and portal QR codes.
- Basic screening flows for selected government schemes; these are not official eligibility decisions.
- Opt-in inspection flows for public documents and images in the private application.
- Optional source-page monitoring with human review for most content changes.

Capabilities depend on the private deployment, configuration, local corpus, optional packages, and external services. This repository does not provide those components.

## Technology stack

The private V12 implementation uses:

- **Backend:** Python, FastAPI, Pydantic, and Uvicorn.
- **Retrieval and orchestration:** BM25, optional ChromaDB vector search, LangChain, and LangGraph.
- **Optional AI services:** Gemini Developer API for selected generation, translation, and vision flows.
- **Frontend:** a browser-based HTML, CSS, and JavaScript interface.
- **Local data:** JSON knowledge records and generated vector indexes; no citizen account database is part of this prototype.

This is a high-level technology summary, not an installation manifest. No dependency files or implementation source are included.

## System architecture

![Bharat Seva system architecture](assets/architecture.svg)

The interface sends a question to the API. The service prepares the query, retrieves relevant passages from the configured corpus, selects bounded evidence, and returns source-linked information. Optional model assistance is subject to evidence checks; otherwise, the application can use source-based responses or ask for clarification.

## RAG implementation overview

1. A permitted knowledge corpus is configured locally.
2. The application splits records into source-linked passages.
3. Lexical retrieval searches the corpus; an optional vector index can provide semantic candidates.
4. Candidate passages are ranked and a bounded evidence context is selected.
5. Optional AI generation can compose a response using that evidence.
6. References and evidence are checked against retrieved material. When suitable generation is unavailable, the application can return source-based information or abstain.

Source matching is not a guarantee of factual correctness, completeness, or current government policy. Users should confirm requirements, fees, and eligibility on the relevant official portal.

## Multilingual capabilities

The application has language handling for **English, Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, and Malayalam**. Its offline normalization and localized responses cover a limited set of phrases and flows; they are not general-purpose translation. Optional model-based translation requires external configuration and has not been independently certified.

## Government service categories

The interface includes entry points for:

- Aadhaar
- PAN cards
- Passports
- Ration cards
- Voter ID
- Driving licences
- Government schemes
- DigiLocker
- GST

Coverage varies by service and by the locally configured corpus. The application does not submit applications, access government accounts, or make official decisions.

## Screenshots and demo assets

- **Architecture illustration:** [`assets/architecture.svg`](assets/architecture.svg), an original, simplified diagram created for this showcase.
- **Application screenshots:** none are included in this draft. No approved screenshot files were present in the project inventory. See [`assets/SCREENSHOTS.md`](assets/SCREENSHOTS.md) for what should be reviewed before adding screenshots.
- **Live demo:** no public demo URL is provided. A demonstration requires the private application and an authorized, reviewed corpus.
- **Sample government documents or datasets:** not included.

No sample conversations, third-party documents, or government content have been copied into this showcase draft.

## Installation and demonstration overview

This documentation-only repository is not installable and does not expose a public API or hosted service. The private V12 application requires its original implementation, a locally provided corpus, and local configuration. Optional AI demonstrations require the owner's separately configured credentials and explicit data-handling choices.

For a safe demonstration, use a reviewed corpus and synthetic, non-personal questions. Do not enter identity numbers, OTPs, credentials, or private documents. Verify all real requirements on official portals.

## Historical validation note

Existing private-project records report 91 Python tests and eight frontend-fixture checks passing. These are historical results, were not rerun for this documentation-only showcase, and do not validate the contents of this repository. The recorded browser check was blocked because Chromium was unavailable.

## Privacy and limitations

- This showcase excludes source code, credentials, private configuration, private datasets, generated vector databases, and the 51-record corpus.
- Answers can be incomplete or out of date; references do not establish that a statement is correct.
- Offline multilingual handling is limited. Optional model-generated translations and answers may be wrong.
- The prototype is not a government service, identity system, application tracker, or eligibility/approval engine.
- The private app is not a hardened public deployment. It should not be exposed as a public service without additional security and operational work.

## Future enhancements

- Review and document redistribution rights and attribution for every corpus item before any dataset release.
- Add approved, privacy-reviewed application screenshots and a short demonstration recording.
- Expand multilingual evaluation with representative users and queries.
- Improve accessibility and usability testing across devices.
- Complete deployment hardening before considering a public-facing service.

## Acknowledgements

We acknowledge the maintainers and communities behind the open-source technologies used in the private implementation, including FastAPI, Pydantic, ChromaDB, LangChain, and LangGraph, as well as the providers of optional AI services. Government service names and portal references identify the destinations this prototype is designed to help users find; they do not imply government affiliation or endorsement. Third-party names and marks belong to their respective owners.

## Showcase contents

The public showcase is limited to:

```text
README.md
assets/
  architecture.svg
  SCREENSHOTS.md
```
