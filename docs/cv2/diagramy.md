9a. Diagram případů užití — aktéři a cíle

![img.png](diagrams/usecaseDiagram.png)


9b. Stavový diagram životního cyklu Reservation

[initial] --create [OP-01: promítání nezačalo & sedadla volná]--> DRAFT
DRAFT --confirm [OP-03: stav=DRAFT & nevypršela & žádný konflikt sedadel (BR-02)]--> CONFIRMED
DRAFT --cancel [OP-04: požadavek uživatele NEBO vypršel TTL]--> CANCELLED
CONFIRMED --cancel [OP-04: splněn časový limit pro zrušení (BR-03)]--> CANCELLED

![img.png](diagrams/state_diagram_v1.0.png)


9c. Diagram aktivit
![img.png](diagrams/diagramaktivit.png)
