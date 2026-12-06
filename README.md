# Panel de Análisis · Departamento de Lengua Castellana y Literatura

Aplicación web autocontenida en **HTML, CSS nativo y JavaScript** (sin dependencias de Tailwind CSS) diseñada para analizar los resultados académicos y el seguimiento de la programación didáctica a partir de un archivo Excel de 15 columnas.

## Características principales

- **Portada interactiva y carga de Excel**:
  - Zona de arrastrar y soltar (`drag & drop`) y selección de archivos `.xlsx`, `.xls` o `.csv` procesados localmente en el navegador mediante **SheetJS**.
  - Ventana modal con **Instrucciones de uso** y detalle de las 15 columnas esperadas.
  - Botón **Probar con datos ficticios** para explorar el panel con un conjunto de ejemplo de ESO y Bachillerato.
- **Análisis del aprendizaje**:
  - Datos ordenados por nivel/curso (1º de ESO, 2º de ESO, 3º de ESO, 4º de ESO, 1º de Bachillerato, 2º de Bachillerato...), asignatura y desglosados por grupo (A, B, C...).
  - Cálculo y visualización del número total de aprobados, número total de suspensos, porcentaje de aprobados y porcentaje de suspensos.
  - Gráficos interactivos con **Chart.js** por nivel/curso, por asignatura y por cada nivel y etapa comparando grupos, incluyendo líneas de media de aprobados (verde) y suspensos (roja).
- **Seguimiento de la programación**:
  - Desglose por nivel, asignatura y grupo (A, B, C...) con las situaciones de aprendizaje trabajadas, listado de criterios del nivel marcando los evaluados, valoración general del aprendizaje, seguimiento de las medidas de atención a la diversidad y propuestas de mejora.
- **Exportación a PDF y reinicio de sesión**:
  - Generación de un informe en **PDF** paginado con portada y paleta en tonos pastel mediante **jsPDF** y **jspdf-autotable**, incluyendo desglose de aprobados y suspensos por asignatura, situaciones trabajadas por niveles y filas por grupo en ambos apartados.
  - Opción para borrar los datos cargados y volver a la portada inicial.

## Formato del archivo Excel (15 columnas)

1. **Columna 1**: Marca temporal
2. **Columna 2**: Curso
3. **Columna 3**: Etapa
4. **Columna 4**: Asignatura
5. **Columna 5**: Grupo
6. **Columna 6**: Situaciones de aprendizaje trabajadas hasta la fecha
7. **Columna 7**: Criterios de evaluación evaluados hasta la fecha
8. **Columna 8**: Valoración general del aprendizaje alcanzado
9. **Columna 9**: Propuestas de mejora
10. **Columna 10**: Docente
11. **Columna 11**: Número total de aprobados
12. **Columna 12**: Porcentaje de suspensos
13. **Columna 13**: Porcentaje de aprobados
14. **Columna 14**: Número total de suspensos
15. **Columna 15**: Seguimiento de las medidas de atención a la diversidad

## Autoría

Creada por **El loco de la mochila** en **2026**.  
Blog: [https://blogsaverroes.juntadeandalucia.es/ellocodelamochila/](https://blogsaverroes.juntadeandalucia.es/ellocodelamochila/)
