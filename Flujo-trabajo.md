```mermaid

flowchart LR

R(requirements) ----o|Satisfied by| US(User Story)

US ---->|Breaks down into| T(Task)

T ---->|completed when|PR(Pull Request)

PR ----o |verified by|CT(Complete Test)

PR ----x IT(Incomplete Test)

```