# Modelos de optimización con Pyomo y Gurobi

Problemas de programación lineal, entera y por metas resueltos en la asignatura de Optimización (3.º de Ingeniería Matemática, Comillas ICAI, curso 2026-2027). Cada cuaderno define los conjuntos, parámetros, variables, restricciones y función objetivo del modelo, lo resuelve y comenta la solución.

| Carpeta | Problema |
|---|---|
| [Three_Products](Three_Products) | Reparto de la producción de tres productos entre seis fábricas para maximizar el beneficio |
| [Car_renting](Car_renting) | Elegir el tipo de coche de alquiler en cada país de un viaje, minimizando combustible y cambios de coche |
| [Charter_Flights](Charter_Flights) | Elegir los aviones chárter más baratos que transportan a todos los pasajeros |
| [Database](Database) | Reparto de documentos entre ficheros para minimizar el tiempo esperado de consulta |
| [Exams](Exams) | Repartir los días de estudio entre cuatro exámenes para maximizar los aprobados o la nota media |
| [Factory_of_Electronic_Parts](Factory_of_Electronic_Parts) | Programación por metas: qué piezas fabricar y cuántas |
| [Paper_Roll_Cut](Paper_Roll_Cut) | Corte de bobinas de papel (*cutting stock*) |
| [Two_Pipelines](Two_Pipelines) | Flujo por una red de dos tuberías minimizando la penalización por demanda no atendida |
| [basket_team](basket_team) | Selección de un equipo de baloncesto entre nueve candidatos |

## Cómo ejecutarlo

Se necesita Python 3, Jupyter y Pyomo, y Gurobi con una licencia válida (la académica es gratuita).

```bash
pip install jupyter pyomo pandas gurobipy
jupyter notebook
```

## Autores

Alonso Bernabé, Miguel Pajuelo y Miguel Sobral.
