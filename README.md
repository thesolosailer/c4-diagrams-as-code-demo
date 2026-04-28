# C4 Model as Code – Demo Repository

This repository contains two C4 model diagrams (System Context and Container) written as **Mermaid code**.  
The diagrams are plain text, version‑controlled, and render automatically on GitHub.

## Diagrams

- [System Context Diagram](./system-context.md)
- [Container Diagram](./container-diagram.md)

## How to view

- **On GitHub:** open any `.md` file – Mermaid diagrams render automatically.
- **Locally:** use a Markdown previewer with Mermaid support (VS Code + Mermaid extension, Typora, etc.).
- **Online:** copy the code block to [mermaid.live](https://mermaid.live).

## Exercise: Add a Cache container (Redis) between the API and the database.

1. Fork or clone this repository.
2. Open `container-diagram.md`.
3. Locate the first Mermaid code block (without the cache).
4. Add a new container definition:
    Container(cache, "Cache", "Redis", "Caches frequent queries.")
5. Add a new relationship:
    Rel(api, cache, "Reads/Writes", "Key‑value")
6. Modify the existing database relationship to indicate it’s a fallback:
    Rel(api, db, "Reads/Writes", "SQL") --> Rel(api, db, "Reads/Writes (fallback)", "SQL")
7. After adding the cache, the API should check the cache before querying the database.
8. Commit and push – watch the diagram update on GitHub.

## Why this matters

Diagrams as code bring architecture documentation into your normal Git workflow – diffs, code review, CI/CD generation, and no more outdated PNGs.