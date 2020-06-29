# Descripción de las carpetas :card_index_dividers:
**1. Analysis:** Esta carpeta contiene dos archivos de código en R que lidian con la limpieza de datos a nivel municipal y a nivel estatal (aquí se incluye también información nacional y de la Zona Metropolinata del Valle de México o _ZMVM_).

**2. Automatization:** La carpeta de de automatización incluye varios archivos de código en R que automatizan tareas tales como descargar los datos oficiales, compararlos con los datos generados por los códigos de limpieza e incluso generar reportes diarios, entre otros.

**3. Data raw:** Aquí se guarda la información cruda a partir de la cual se construyen las bases de datos que son la fuente principal para todos los productos de PADeCI. Se trata de las bases diarias que la Secretaría de Salud sobre número de casos sospechosos y confirmados en el país. También incluye datos poblacionales necesarios para el modelaje estadístico.

**4. Data validation:** La validación de los datos consiste en registros diarios tanto de la información reportada por las autoridades mexicanas, así como de los datos generados por el proceso de limpieza de PADeCI.

**5. Data:**  La carpeta de datos contiene todas las bases limpias, las cuales incluyen:
- Información a nivel municipal (actualizada semanalmente)
- Información a nivel estatal (actualizada diariamente)
  - Incluye datos nacionales 
  - También información de la Zona Metropolitana del Valle de México (ZMVM)