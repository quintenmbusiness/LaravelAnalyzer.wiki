# Laravel Analyzer

Laravel Analyzer is a modular analysis and tooling framework designed to inspect, understand, and enhance Laravel applications at a structural level.

It focuses on code analysis, metadata extraction, and developer tooling, with the goal of making large or complex Laravel projects easier to reason about, extend, and maintain.

---

## Purpose

The primary goals of Laravel Analyzer are:

- Provide deep insight into Laravel applications without requiring heavy manual work — simply extract data and use it how you see fit
- Extract structured metadata from routes, controllers, translations, and databases
- Enable developer tools such as editors, generators, and validators
- Serve as a foundation for automated refactoring and project intelligence

Laravel Analyzer is built to be **non-invasive**, **extensible**, and **framework-aware**.

---

## What It Does

Laravel Analyzer can:

- Analyze routes and controller actions
- Inspect translation usage and translation files
- Extract database schema and relationships without requiring a single Eloquent model to exist
- Provide tooling for inline editing and validation of what exists and what does not yet exist
- Generate structured objects from existing Laravel projects

---

## Modular Architecture

The project is divided into independent modules, each responsible for a specific domain while still being able to complement one another and amplify their power in the hands of skilled developers.

Each module:

- Has a clearly defined responsibility
- Exposes structured data or tooling
- Can be used standalone or combined with other modules

---

## Core Modules

### Translation Module
Analyze, edit, and validate Laravel translations.

### Routing Module
Inspect routes, controllers, and middleware usage.

### Database Module
Extract schema, columns, and relationships from the database, including complex relationships that are automatically discovered.

---

## Who This Is For

Laravel Analyzer is intended for:

- Developers working on large or long-lived Laravel projects
- Tool builders and package authors
- Teams that need insight into legacy codebases
- Anyone building meta-tools on top of Laravel

It is not a replacement for Laravel itself, but a companion for understanding applications and building advanced tooling on top of them.

---

## Getting Started

Start by exploring the module documentation:

- Translation Module  
- Routing Module  
- Database Module  

Each module page explains its purpose, exposed data, and potential use cases.

---

## Philosophy

Laravel Analyzer follows a few core principles:

- Read first, modify second
- Structure over heuristics
- Explicit over magic
- Tooling should enhance applications, not control them

---

## Roadmap

The project is actively evolving. Planned areas include:

- Code generation utilities
- Project-wide validation tools
- Automatic project refactoring

---

## Contributing

Contributions are not actively sought at this time.  
However, ideas are always welcome — and strong proposals may lead to accepted contributions with proper credit.
