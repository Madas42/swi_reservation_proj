# Architektonické pohledy (G)

## G1 - Kontextový diagram

![img.png](diagrams/diagram%20contexxt%20system.png)

## G2 - Diagram TO-BE

![img.png](diagrams/tobe_diagram.png)

## G3 - Vlastnictví přechodů

| Přechod                       | Vlastník rozhodnutí       | Kdo může přechod pouze vyžádat   |
|-------------------------------|--------------------------|-----------------------------------|
| DRAFT -> PENDING_APPROVAL     | [Reservation Management] | Zákazník (Uživatel)               |
| PENDING_APPROVAL -> CONFIRMED | [Approval Workflow]      | Admin                             |
| PENDING_APPROVAL -> REJECTED  | [Approval Workflow]      | Admin                             |

## G4 - Mapování runtime/nasazení

![img.png](diagrams/runtime_deployment%20mapping.png)
