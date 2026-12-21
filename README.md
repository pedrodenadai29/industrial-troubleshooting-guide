# Industrial Troubleshooting Guide

[Português (Brasil)](README.pt-BR.md) · [Automated checks](https://github.com/pedrodenadai29/industrial-troubleshooting-guide/actions) · [Visual portfolio](https://github.com/pedrodenadai29/pedrodenadai29/blob/main/docs/portfolio-previews.md)

## Overview

Progressive Web App for browsing generic industrial troubleshooting guidance. The public catalog has eight synthetic examples in eight families.

## How do I investigate a symptom?

1. Choose an equipment family or enter part of a symptom. The search ranks cards using fragments and synonyms.
2. Open the closest match and work through its questions using the observations available.
3. If observations diverge from the example, return to the list and refine the query. The synthetic cases illustrate how guided diagnosis works.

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

For configuration details and limitations in Portuguese, see [README.pt-BR.md](README.pt-BR.md).
