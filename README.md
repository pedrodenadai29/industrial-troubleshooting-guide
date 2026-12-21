# Industrial Troubleshooting Guide

![JavaScript](https://img.shields.io/badge/JavaScript-16324F?style=flat-square) ![PWA](https://img.shields.io/badge/PWA-096B66?style=flat-square) ![Web Speech API](https://img.shields.io/badge/Web_Speech_API-365B89?style=flat-square)

[Português (Brasil)](README.pt-BR.md) · [Automated checks](https://github.com/pedrodenadai29/industrial-troubleshooting-guide/actions) · [Visual portfolio](https://github.com/pedrodenadai29/pedrodenadai29/blob/main/docs/portfolio-previews.md)

## Overview

Progressive Web App for browsing generic industrial troubleshooting guidance. The public catalog has eight synthetic examples in eight families.

## Worked example

Different teams may use different names for a symptom. The guide provides two routes to the relevant diagnostic procedure.

| Scenario | How to read it |
| --- | --- |
| Equipment family known | Browse the family and compare its cards. |
| Only part of the report is available | Search the fragment and check the context of ranked matches before following the questions. |

## How do I investigate a symptom?

1. Choose an equipment family or enter part of a symptom. The search ranks cards using fragments and synonyms.
2. Open the closest match and work through its questions using the observations available.
3. If observations diverge from the example, return to the list and refine the query. The synthetic cases illustrate how guided diagnosis works.

## Workflow

```mermaid
flowchart TD
    A["Family"] --> C["Cards"]
    B["Search term"] --> C
    C --> D["Guided steps"]
    E["Observations"] --> D
```

**Explore the code** · [index.html](index.html)

## Features

- Diagnostic catalog and guided workflows; family-based navigation and cards.
- Fragment and synonym search with ranked results; optional voice recognition.
- Responsive light/dark themes, app-shell cache and controlled PWA updates.

## Visual demonstration

![Industrial troubleshooting guide — synthetic catalog](https://raw.githubusercontent.com/pedrodenadai29/pedrodenadai29/f6f7206f326c75eed7453d5fefc416accbfad204/docs/previews/guia-de-diagnostico.jpg)

Reviewed local interface after startup.

## Technology stack

HTML, CSS, JavaScript, Service Worker, Cache API, Web App Manifest, Web Speech API and local Lucide library.

## Installation and usage

Requires a modern browser and Python. On Windows, run `iniciar-servidor-facchini-multissistemas.bat`. The server binds to `127.0.0.1`; use localhost or HTTPS to test PWA installation and service-worker behavior.

## Data, security and limitations

There is no backend or dedicated database. The catalog uses synthetic guidance, not authorized operating procedures. Keep internal system names, machine identifiers, network addresses, credentials and corporate incidents out of the public repository.

## Project documentation

[Changelog](CHANGELOG.md) · [Project context](PROJECT_CONTEXT.md) · [Security](SECURITY.md)
