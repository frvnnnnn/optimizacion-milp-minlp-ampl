# Optimización entera mixta: MILP y MINLP con AMPL y Gurobi

Modelo de asignación de cargas de trabajo de ciencia de datos a centros de cómputo: qué centros habilitar, cuánto trabajo de cada actividad asignar a cada uno y cómo enviar los datos desde los repositorios. Incluye un análisis de complejidad computacional y una extensión no lineal.

> Proyecto semestral de Optimización (Ingeniería Civil en Ciencia de Datos, PUCV).

## Problema

- **Decisiones:** habilitar o no cada centro (variable binaria), trabajo por actividad y centro (continua) y flujo de datos desde cada repositorio (continua).
- **Objetivo:** maximizar el beneficio neto (beneficio de las actividades − costo de transporte − costo fijo de los centros).
- **Restricciones:** capacidad de CPU y GPU, balance de datos, oferta de los repositorios y mínimos y máximos por actividad.
- **Tres variantes:** libre, con compatibilidad entre centros y actividades, y con compatibilidad más presupuesto.

## Qué se hizo

1. Formulación matemática y modelado en **AMPL**, resuelto con **Gurobi**.
2. Verificación independiente de cada solución con NumPy (capacidades, balances y valor objetivo).
3. Experimento con 3 tamaños de instancia (hasta 800 centros y **72.800 variables**), 3 variantes y 3 repeticiones, con límite de 120 s por ejecución.
4. Relajación lineal y brecha de integralidad.
5. Extensión **MINLP** con rendimientos decrecientes (función logarítmica) en las actividades de entrenamiento.

## Resultados

- Las 27 ejecuciones MILP terminaron con **óptimo certificado** (brecha < 0,01 %). La instancia grande se resolvió en unos 10 s.
- La relajación LP fue muy ajustada (brecha de integralidad ≤ 0,04 %) y se resolvió en 2–12 % del tiempo del MILP.
- En el MINLP, los rendimientos decrecientes redujeron el trabajo de entrenamiento (por ejemplo, de 979 a 569 en la instancia grande) y reasignaron recursos hacia otras actividades.

![Tiempo, nodos y brecha](complejidad_milp.png)

## Cómo ejecutarlo

Necesitas una licencia gratuita de [AMPL Community Edition](https://ampl.com/ce). Luego:

```bash
pip install -r requirements.txt
jupyter notebook milp_minlp_ampl.ipynb
```

El notebook explica cómo activar la licencia en la celda correspondiente.

**Tecnologías:** Python · AMPL · Gurobi · programación lineal entera mixta (MILP) · MINLP · relajación lineal · NumPy · pandas · Matplotlib
