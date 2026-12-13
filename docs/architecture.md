# System architecture

Conceptual architecture of the project; not every component is implemented.

```mermaid
flowchart TD
  A[Raspberry Pi 5] --> B[MagicMirror² display]
  A --> C[Custom application services]
  C --> D[Calendar integration]
  C -. Planned .-> E[Voice interface]
  A -. Planned .-> F[Motion sensing]
  B --> G[Display behind one-way mirror]
```

The design separates presentation, service integration, and hardware interfaces to support modular development. Authentication and personal data remain outside the public showcase.
