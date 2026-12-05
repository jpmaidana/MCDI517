# Caso ESI · Ingreso laboral de personas ocupadas

**Problema:** muchos postulantes a programas sociales trabajan en la informalidad o por cuenta propia y no tienen ingresos verificables. El caso propone estimar el **ingreso mensual del trabajo principal** a partir de características que una persona puede declarar (edad, educación, ocupación, rama, formalidad, horas, comuna), para ubicarla en su tramo socioeconómico.

- **Tipo de problema:** regresión. Se modela el logaritmo del ingreso en pesos de octubre de 2025.
- **Unidad de análisis:** persona ocupada en un año de encuesta.
- **Datos:** Encuesta Suplementaria de Ingresos (ESI) 2022, 2023, 2024 y 2025 del INE, apiladas, más la tasa de pobreza por comuna 2022 del Ministerio de Desarrollo Social y Familia. Los notebooks descargan los datos automáticamente.

## Evaluaciones

| Evaluación | Contenido |
|---|---|
| [Formativa 1](Formativas/F1/) | Mapa conceptual del planteamiento del problema (`.pptx` editable) |
| [Sumativa 1](Sumativas/S1/) | Planteamiento estratégico y preparación de datos: informe (`.docx`) y notebook (`.ipynb`), en dos versiones |

## Sumativa 1: dos versiones

Las dos versiones solo se diferencian en el uso del factor de expansión de la encuesta (`fact_cal`). La limpieza, las variables y la propuesta de modelamiento son iguales en ambas.

- **[Sin factores](Sumativas/S1/sin_factores/):** el análisis exploratorio describe la muestra. El informe justifica no ponderar por tres razones:
  1. El objetivo es predecir el ingreso de cada persona según sus características, no estimar totales de la población.
  2. El modelo se aplicará a postulantes, no a todos los ocupados del país.
  3. Ponderar reduciría la muestra efectiva de 146 mil a unas 77 mil observaciones.
- **[Con factores](Sumativas/S1/con_factores/):** el análisis, el entrenamiento y las métricas se ponderan, porque la muestra no es autoponderada. Por ejemplo, la Región Metropolitana es el 20,8 % de la muestra pero el 44,9 % de la población ocupada.

En ambas versiones, el factor se usa para comprobar que los datos reproducen las cifras oficiales del INE. Se usa `fact_cal` (y no `fact_cal_esi`, que también trae la base) porque reproduce las medianas oficiales con diferencias menores a 0,2 %.

## Decisiones principales de la Sumativa 1

- **Población:** ocupados con ingreso mayor que cero (146.382 observaciones de 126.189 personas).
- **Valores extremos:** se acotan en escala logarítmica, sin eliminar filas, para no excluir a quienes menos ganan.
- **Equidad:** el sexo y la nacionalidad no se usan para predecir; solo para revisar si el error es mayor en algún grupo.
- **Validación:** agrupada por persona (el 16 % aparece en más de un año), con 2025 reservado como prueba final.
- **Métrica:** error absoluto medio en escala logarítmica, más el porcentaje de ingresos bajos que el modelo sobrestima en más de 25 %.
