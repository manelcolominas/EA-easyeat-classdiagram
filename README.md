```mermaid

flowchart TD
A[Inici] --> B{Tens dades?}
B -- Sí --> C[Processar dades]
B -- No --> D[Demanar dades]
D --> B
C --> E[Mostrar resultat]
E --> F[Fi]

```