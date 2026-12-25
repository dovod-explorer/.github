# DOVOD Explorer

**Understand software architecture. Guide agentic development.**

DOVOD Explorer helps people understand and evolve software systems without having to work directly with the source code. It brings software architecture, functional behavior and evidence together in an interactive engineering model.

[Product portfolio](https://alex-mk-projects.alexmakeev81.chatgpt.site/en/) · [Community](https://t.me/dovod_explorer_chat) · [Project updates](https://t.me/dovod_explorer) · [YouTube](https://www.youtube.com/@DovodExplorer)

## Why DOVOD Explorer?

AI coding agents make implementation faster, but a human still needs to understand what the system does, which components are responsible for its behavior, and what must remain true when it changes. DOVOD Explorer is designed around that need: **comprehension first, evidence before conclusions, and engineering decisions that remain connected to product intent.**

The Explorer provides complementary views of structural and functional architecture, scenarios and their alternative execution paths, component responsibilities, and the evidence behind architectural conclusions. Models are reconstructed from a specific version of a codebase; a static model is not a running system or proof of runtime behavior.

## Architecture studies

| Study | What it demonstrates |
| --- | --- |
| **Kilo text editor** | A compact example of input handling, editing operations, file loading and saving. Consider a short write or save error: the model shows why a failed write must not be treated as successful persistence. |
| **UNIX V6 kernel** | A substantially larger historical system, explored through architecture and user scenarios. In the file-read scenario, the model distinguishes a completed cached buffer from a branch that requests device I/O and waits for completion. |

The current Atlas models cover 29 elements and 11 scenarios for Kilo, and 458 elements and 121 scenarios for UNIX V6. These are model coverage figures, not a claim that every scenario has been dynamically executed or independently verified.

**[Architecture Atlas](https://dovod-explorer.alexmakeev81.chatgpt.site/)** — the interactive demonstration is currently access-restricted. Public product material is available on the portfolio and community channels above.

## Agentic engineering

DOVOD is developed alongside ACDEF and CAB, approaches to making agentic engineering more explicit and governable. The workflow is intended to connect desired product behavior with scoped tasks, architectural responsibility, acceptance criteria and supporting evidence.

The **Agent Kit** is the companion toolkit for a coding agent to examine a repository, reconstruct a model, validate available evidence and assemble a standalone Explorer. It is designed for a local workflow using Git, Node.js and a Chromium browser. Current Preview distributions and the Agent Kit are restricted to authorized testers; this public page does not grant access to private code or distribute an unreviewed release.

## Participate

We welcome practical feedback on architecture comprehension, source-grounded models, engineering governance and the usability of AI-assisted development tools. Join the [DOVOD Explorer community](https://t.me/dovod_explorer_chat) to discuss examples, propose improvements or report issues. Please do not share confidential source code or project data.

---

**DOVOD Explorer** — архитектурный навигатор для понимания и развития программных систем с помощью AI-агентов. Мы исследуем, как сохранить понимание продукта и его архитектуры, когда реализация всё чаще поручается агентам. [Новости](https://t.me/dovod_explorer) · [Сообщество](https://t.me/dovod_explorer_chat) · [Портфолио](https://alex-mk-projects.alexmakeev81.chatgpt.site/)

Created by [Alex Mk](https://github.com/iGynLoD), Product Builder and Agentic Engineering Expert.
