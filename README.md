# 📚 Markdown Documentation Templates

A structured **documentation framework for software projects** built using Markdown.

This repository provides a **ready-to-use documentation structure** that helps teams maintain clear and consistent documentation for:

* System architecture
* APIs
* Database schemas
* Feature specifications
* Coding standards
* AI prompt governance

It can be used as a **knowledge base or documentation backbone** for backend systems, AI platforms, SaaS products, or internal engineering documentation.

---

# 🧭 Repository Navigation

Use this map to quickly find documentation.

```
Templates-for-md-files
│
├── .github/
│   ├── copilot-instructions.md
│   └── prompts/
│       ├── create-api.prompt.md
│       ├── create-service.prompt.md
│       ├── create-migration.prompt.md
│       ├── generate-unit-tests.prompt.md
│       └── generated/
│           └── create-ticket/
│
├── AI_CONTEXT.md
│
└── docs/
    ├── architecture/
    │   ├── system-overview.md
    │   └── boundaries.md
    │
    ├── api/
    │   └── request-response-models.md
    │
    ├── database/
    │   └── schema.md
    │
    ├── features/
    │   └── create-ticket.md
    │
    ├── standards/
    │   └── coding-standards.md
    │
    └── ai-governance/
        └── prompt-registry/
            └── chatgpt/
                └── controller-system-prompt.md
```

---

# 📂 Directory Guide

## `.github/`

Contains **AI development instructions and prompt templates** used by tools like:

* GitHub Copilot
* ChatGPT
* Claude
* Cursor

### Files

**`copilot-instructions.md`**
Guidelines for how AI assistants should generate code in the project.

### Prompt Templates

Located in:

```
.github/prompts/
```

These templates standardize how AI generates project components.

Examples:

| File                          | Purpose                      |
| ----------------------------- | ---------------------------- |
| create-api.prompt.md          | Generate API endpoints       |
| create-service.prompt.md      | Generate service layer       |
| create-migration.prompt.md    | Generate database migrations |
| generate-unit-tests.prompt.md | Generate test cases          |

Generated prompts are stored in:

```
.github/prompts/generated/
```

---

# 🧠 AI Context

## `AI_CONTEXT.md`

This file provides **global context for AI assistants** interacting with the repository.

It helps AI tools understand:

* system architecture
* coding conventions
* project boundaries
* documentation structure

This ensures AI-generated code follows **consistent project rules**.

---

# 📘 Documentation (`docs/`)

This directory contains the **core knowledge base of the system**.

Each folder represents a major area of documentation.

---

# 🏗 Architecture Documentation

Location:

```
docs/architecture/
```

Describes the **overall system structure and design decisions**.

### Files

| File               | Description                           |
| ------------------ | ------------------------------------- |
| system-overview.md | High-level architecture overview      |
| boundaries.md      | Defines system and service boundaries |

This section helps developers understand **how the system is organized**.

---

# 🔌 API Documentation

Location:

```
docs/api/
```

Defines the **API interface and data models** used by the system.

### Files

| File                       | Description                         |
| -------------------------- | ----------------------------------- |
| request-response-models.md | API request and response structures |

Useful for developers integrating with the backend.

---

# 🗄 Database Documentation

Location:

```
docs/database/
```

Documents the **database schema and entity relationships**.

### Files

| File      | Description                       |
| --------- | --------------------------------- |
| schema.md | Database tables and relationships |

This helps maintain a shared understanding of **data models and storage design**.

---

# ⚙ Feature Documentation

Location:

```
docs/features/
```

Describes **individual system features and workflows**.

### Files

| File             | Description                                   |
| ---------------- | --------------------------------------------- |
| create-ticket.md | Documentation for the ticket creation feature |

Feature documentation typically includes:

* purpose
* workflow
* API usage
* database changes

---

# 📏 Engineering Standards

Location:

```
docs/standards/
```

Defines **development guidelines and coding practices**.

### Files

| File                | Description                |
| ------------------- | -------------------------- |
| coding-standards.md | Project coding conventions |

This ensures code consistency across the project.

---

# 🤖 AI Governance

Location:

```
docs/ai-governance/
```

Contains documentation related to **AI prompt management and governance**.

Example path:

```
docs/ai-governance/prompt-registry/chatgpt/
```

### Files

| File                        | Description                                  |
| --------------------------- | -------------------------------------------- |
| controller-system-prompt.md | System prompt used for AI-driven controllers |

This ensures AI-generated components follow **consistent system rules**.

---

# 🔄 Recommended Documentation Workflow

When implementing a new feature:

### 1️⃣ Update architecture if required

```
docs/architecture/
```

### 2️⃣ Define API contracts

```
docs/api/
```

### 3️⃣ Update database schema

```
docs/database/
```

### 4️⃣ Document the feature

```
docs/features/
```

### 5️⃣ Follow coding standards

```
docs/standards/
```

### 6️⃣ Update AI prompts if needed

```
.github/prompts/
```

---

# 🎯 Use Cases

This repository structure works well for:

* Backend API projects
* AI-enabled platforms
* SaaS systems
* Microservices architectures
* Internal engineering documentation
* Developer knowledge bases

---

# ⭐ Goal of This Repository

The goal of this project is to provide a **clean and scalable documentation structure** so that:

* developers understand systems quickly
* documentation stays consistent
* AI tools can generate accurate code
* projects remain easy to maintain

---

# 📌 Tip

Treat this repository as a **documentation template for new projects**.

You can clone it and reuse the structure to quickly build a **well-documented software system**.
