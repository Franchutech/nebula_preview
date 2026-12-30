<div align="center">

# NÉBULA
### Hybrid AI · Interactive Spatial Portfolio

**A portfolio you can talk to, not just scroll through.**

[![Live application](https://img.shields.io/badge/OPEN_LIVE_APPLICATION-102C46?style=for-the-badge&logo=vercel&logoColor=white)](https://nebula-francellarojas.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/CONTACT_FRANCELLA-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/francellarojascastillo/)

[![NÉBULA spatial portfolio](assets/overview.webp)](https://nebula-francellarojas.vercel.app/)

![Angular 22](https://img.shields.io/badge/Angular_22-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-171717?style=flat-square&logo=threedotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-202020?style=flat-square&logo=express&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

</div>

## The idea

NÉBULA began as a personal challenge: to turn a traditional professional portfolio into a practical demonstration of how software, applied AI and immersive interfaces can work together.

## The challenge

Traditional portfolios present static pages. NÉBULA makes professional information explorable through conversation, voice, guided storytelling and a spatial 3D interface. The challenge was to make the assistant useful even without a paid generative model, while protecting information that does not belong in a public portfolio.

## Experience

| Arrival experience | Main portfolio |
| :---: | :---: |
| [![Welcome screen](assets/welcome.jpg)](assets/welcome.jpg) | [![Portfolio overview](assets/overview.webp)](assets/overview.webp) |
| Cinematic introduction and choice of guided or independent exploration. | Spatial navigation with three featured applications and an always-available assistant. |


| Explore the project gallery | Ask NÉBULA |
| :---: | :---: |
| [![Project workspace](assets/project-workspace.jpg)](assets/project-workspace.jpg) | [![Intelligence workspace](assets/intelligence.webp)](assets/intelligence.webp) |
| Project case studies, real galleries and architecture. | Natural-language interaction and observable intelligence routing. |

| Full-screen project gallery | Contextual profile panel |
| :---: | :---: |
| [![Full-screen viewer](assets/full-screen-gallery.jpg)](assets/full-screen-gallery.jpg) | [![Profile panel](assets/profile.webp)](assets/profile.webp) |
| Inspect real application screenshots at full size. | Explore approved professional information in the contextual workspace. |

*Real application captures, including the expanded project gallery. Voice availability and autoplay depend on the visitor’s browser and preferences.*

## Architecture

```mermaid
flowchart TD
    U["Visitor · text or voice"] --> FE["Angular 22 · Three.js spatial interface"]
    FE --> API["Node.js / Express API"]
    API --> G["Input validation · context"]
    G --> R{"Hybrid intelligence router"}
    R --> K["Local knowledge engine"]
    R -. "Optional when enabled" .-> M["Generative model"]
    M -. "Unavailable" .-> K
    K --> V["Response and action validation"]
    M --> V
    V --> OUT["Answer · safe navigation action"]
    OUT --> FE
    FE --> S["Browser voice · captions"]
```

The local knowledge layer answers approved professional and personal questions, recognizes intents and supports context-aware conversation. Structured actions connect the assistant to the interface; validated actions open the relevant section rather than allowing unrestricted execution. Optional model integration is separated from core functionality. The public deployment can work without a generative API.

## Engineering decisions

| Problem | Implementation |
| :--- | :--- |
| Model dependence and unpredictable usage | Local-first routing; optional escalation; bounded requests and fallback. |
| Natural language as an interface | Recognized intents map to allowlisted navigation actions. |
| Public-data boundary | Approved knowledge, input and output checks, scoped context and server-side configuration. |
| Accessibility and interaction | Bilingual text, browser-dependent speech, captions, voice controls and guided tour. |
| Delivery | Angular production build, Node backend and Vercel deployment. |

## See it working

1. Open the **[live application](https://nebula-francellarojas.vercel.app/)** and choose guided tour or self-directed exploration.
2. Ask “What projects has Francella built?” or “Show me LUMORA”.
3. Ask a follow-up in Spanish or English; explore the project gallery and its full-size screenshots.
4. Ask “What interesting facts do you know about Francella?” to try the local personal knowledge topic.

Voice availability depends on the visitor's browser and device. Text interaction remains available.

## Technical evidence

- **Live deployment:** public application hosted on Vercel; visitors do not need an account.
- **Interaction:** bilingual text and voice, ten guided-tour chapters, 28 validated navigation actions, contextual dialogue and visual project galleries.
- **Automated regression suite:** 45 tests passed in the December 30, 2026 verification, covering routing, personal knowledge, dialogue, actions, safety and voice selection.
- **Applied AI:** knowledge engineering, intent recognition, context management, constrained tool-like actions, optional model routing and evaluation.
- **Scope:** this is a working portfolio assistant, not a general-purpose autonomous agent. External services and generative inference depend on configuration.

---

## Resumen en español

Portfolio interactivo con asistente híbrido bilingüe, reconocimiento de intenciones, acciones de navegación, visualización espacial y recorrido guiado. El proyecto está desplegado y se puede explorar directamente desde el botón superior.

## Source code & technical review

This public repository is a curated engineering case study, not the implementation repository. The original source, configuration and private knowledge are intentionally excluded.

**Recruiters and technical reviewers:** to request a code walkthrough, architecture discussion or access for technical evaluation, contact **Francella Rojas** through her [interactive portfolio](https://nebula-francellarojas.vercel.app/) or [LinkedIn](https://www.linkedin.com/in/francellarojascastillo/).


<p align="center"><a href="https://github.com/Franchutech">Francella Rojas · GitHub</a> · <a href="https://nebula-francellarojas.vercel.app/">NÉBULA · Live portfolio</a></p>
