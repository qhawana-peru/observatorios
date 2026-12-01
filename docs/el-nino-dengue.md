# Salud en el Observatorio El Niño: dengue, leptospirosis y diarreas (piloto)

Desde el 25 nov 2026 (dengue) y el 1 dic 2026 (leptospirosis, enfermedades diarreicas agudas y series semanales). Responde a una pregunta frecuente: ¿el aumento de estas enfermedades tiene que ver con El Niño?

## Qué se publica
- **Series semanales** de 2026 frente a años de comparación, desde la semana 1, con las fechas de la alerta de El Niño marcadas (alerta del ENFEN del 13 feb, Niño Costero fuerte del 15 jun, extraordinario del 28 ago y DS 149-2026-PCM del 3 nov). Archivo: `el-nino/datos/enfermedades_semanal.csv` (enfermedad, ámbito, año, semana, casos).
  - Dengue: 2023, 2024, 2025 y 2026; Perú y nueve departamentos (Tumbes, Piura, Lambayeque, La Libertad, Áncash, Cajamarca, Lima, Ica y Callao).
  - Leptospirosis: 2022 a 2026; Perú y las cuatro regiones del piloto.
  - EDA: 2024 a 2026 (episodios); Perú y las cuatro regiones del piloto.
- **Tablas por departamento** con los casos acumulados hasta la misma semana de cada año: `dengue_cdc.csv` (2021-2026) y `leptospirosis_cdc.csv` (2022-2026).
- **Cifras nacionales** (defunciones, hospitalizaciones, casos de la semana), fechas de corte, hitos y alertas: `el-nino/config/enfermedades.json`.
- En la página, pestaña 4 Impacto: gráfico semanal con selector de enfermedad y región, y tabla de las cuatro regiones del piloto.

## Fuentes (CDC-MINSA)
| Enfermedad | Sala situacional | Qué se toma |
|---|---|---|
| Dengue | [Metaxénicas](https://app7.dge.gob.pe/maps2/shiny_metaxenicas_web/) | Gráfico "Tendencia acumulada de casos, 2023-2026" (pestaña Tendencias) por departamento; tabla "Casos totales por año y departamentos" (pestaña Tablas). |
| Leptospirosis | [Zoonosis](https://app7.dge.gob.pe/maps2/shiny_zoonosis_web/) | Gráfico "Número de casos por semana" (nacional y por departamento) y tabla por departamentos. |
| EDA | [EDA](https://app7.dge.gob.pe/maps2/shiny_eda_web/) | Gráfico "Tendencia acumulada de episodios, 2024-2026" por departamento y tabla de indicadores. |

Controles: la suma de las semanas coincide con el acumulado de la tabla oficial en los tres casos (dengue 125,811 a la semana 46; leptospirosis 17,615 a la 45; EDA 1,361,350 a la 46), y la suma de los departamentos coincide con el total del país.

## Cómo se actualiza (cada semana)
Las salas son aplicaciones Shiny; los botones de descarga no llegan al repositorio. Se leen los datos de los gráficos desde la consola del navegador:
1. **Dengue y EDA (gráficos echarts):** elegir el departamento en el selector, pulsar Procesar y leer `echarts.getInstanceByDom(...)` del gráfico de tendencia acumulada. La serie semanal es la diferencia entre semanas.
2. **Leptospirosis (gráficos plotly):** en Nacional y en Departamentos, leer `el.data` del gráfico semanal. Cada año es un subgráfico: el eje `x` es 2022, `x2` 2023 y así hasta `x5` 2026; se suman probables y confirmados.
3. Copiar las tablas por departamento de la pestaña Tablas.
4. Cambiar `se`, `corte` y `consultado` en `enfermedades.json` y revisar que las sumas cuadren.

## Reglas de lectura
- **Periodos iguales.** Se compara hasta la misma semana de cada año, no años completos.
- **Semanas incompletas.** Los casos se cuentan por la semana de inicio de síntomas y se siguen notificando después. Las dos últimas semanas se sombrean y no se leen como bajada.
- **Coincidencia no es causa.** El CDC-MINSA atribuyó en parte las epidemias de dengue de 2023 y 2024 a El Niño costero y al ciclón Yaku ([AE-CDC N.º 001-2026](https://epipublic.dge.gob.pe/uploads/alertas/alertas_20261_09_145341.pdf)). Calor y lluvias favorecen al vector y el contacto con agua contaminada, pero también pesan el serotipo, la inmunidad previa, el almacenamiento de agua, el saneamiento y el control. El observatorio no atribuye casos a El Niño.
- **Base baja.** 2025 fue un año bajo; el aumento frente a 2025 se lee junto con 2023 (año de El Niño costero).
- **Dos cifras oficiales que no cuadran.** La sala de zoonosis dice que la leptospirosis de 2026 creció 56,9 % frente a 2025 hasta la semana 45, pero sus propias cifras (17,615 frente a 7,584) dan 132 %. Se publica el cálculo con las cifras y se señala la diferencia.

## Pendientes
- Archivar el PDF oficial de la alerta epidemiológica N.º 008-2026 (oct 2026, por El Niño 2026-2027). Hoy solo se conoce por la Agencia Andina.
- Canal endémico (lo que se espera cada semana) en lugar de comparar con años sueltos. La sala de EDA ya lo publica por departamento.
- Leptospirosis y EDA en más departamentos.
- Que una persona de epidemiología revise el método.
