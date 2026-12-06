# Plantillas institucionales como tipos documentales

- **Fecha:** 6 de diciembre de 2026
- **Tarea:** C4 del prompt maestro de la feria (clasificar las 14 plantillas y vincularlas con el cuadro de clasificación documental, CCD, provisional).
- **Alcance:** clasificación y propuesta. No cambia la base de datos, no crea migraciones ni tipos en el catálogo. El importador de ADR-010 solo gestiona series y subseries del cuadro; no crea tipos documentales ni permisos. La creación de tipos y sus permisos corresponde a la migración o semilla de C3.
- **Etiquetas de certeza:** [CONFIRMADO] verificado en el repositorio o en los archivos; [POR VERIFICAR] falta un dato o una decisión de la entidad; [SUPUESTO] razonable pero sin confirmar; [PROPUESTA] propuesta del equipo; [DESCARTADO] se consideró y no se usa.

## 1. Estado del cuadro de clasificación

- [CONFIRMADO] **No existe un CCD aprobado por la entidad en el repositorio.** Las series y subseries que se usan aquí vienen del cuadro de demostración, que el propio código declara como [SUPUESTO] y no aprobado (`apps/api/src/semilla/ccd-demo.ts`), y del CSV ficticio de ejemplo (`docs/ejemplos/cuadro-ejemplo.csv`).
- [CONFIRMADO] Del cuadro de demostración se usan: `100` Gestión contractual; `100.1` Contratos de obra; `100.2` Interventoría; `300` Gestión financiera.
- [CONFIRMADO] El cuadro de demostración **no tiene subseries para actas, reinicios, suspensiones, recibos ni informes de supervisión**. Esas subseries son propuestas nuevas, con códigos que no aparecen ni en el cuadro de demostración ni en el CSV de ejemplo.
- [PROPUESTA] Subseries nuevas, con códigos no usados en las dos fuentes del proyecto (ver sección 5); no se afirma que estén libres en el CCD de la entidad: `100.4` Actas de ejecución de obra; `100.5` Actas de ejecución de interventoría; `100.6` Informes de supervisión; `300.3` Aprobación de precios unitarios no previstos.
- [POR VERIFICAR] La encargada del archivo de la entidad debe validar series y subseries; hasta entonces son provisionales (ADR-010, sección 1).

## 2. Tabla de clasificación (14 plantillas)

Los nombres de la columna «Plantilla» son los nombres de archivo sin la extensión `.dotm`, exactamente como están en la carpeta de formatos (incluido el doble espacio de «CONTRATO INTERVENTORIA  PROPIOS» y el «No» sin punto final de «ACTA DE RECIBO PARCIAL No»).

| # | Plantilla | Tipo documental (propuesto) | Categoría / subtipo | Serie / subserie CCD | Estado de la serie | Editor propuesto [PROPUESTA] | Notas ante ambigüedades |
|---|---|---|---|---|---|---|---|
| 1 | ACTA DE APROBACION DE PRECIOS UNITARIOS NO PREVISTOS | Aprobación de precios unitarios no previstos | Financiera / acta de precios | 300 Gestión financiera / 300.3 Aprobación de precios unitarios no previstos | Subserie propuesta | Contador(a) o tesorero(a); jefe de área correspondiente | [POR VERIFICAR] Categoría ambigua: altera el valor del contrato, pero la regla del usuario no la menciona. Alternativa: jurídica. |
| 2 | ACTA DE INICIO OBRA | Acta de inicio de obra | Operativa / acta de ejecución | 100 Gestión contractual / 100.4 Actas de ejecución de obra | Subserie propuesta | Ingeniero(a) | — |
| 3 | ACTA DE INICIO | Acta de inicio | Operativa / acta de ejecución | 100 Gestión contractual / 100.4 Actas de ejecución de obra | Subserie propuesta | Ingeniero(a) | [POR VERIFICAR] El nombre no indica si es de obra o de interventoría. Si es de interventoría, pasa a 100.5. |
| 4 | ACTA DE MODIFICACION DE CANTIDADES | Modificación de cantidades | Operativa / acta de modificación | 100 Gestión contractual / 100.4 Actas de ejecución de obra | Subserie propuesta | Ingeniero(a) | [POR VERIFICAR] Cambia cantidades técnicas (operativa) y también el valor del contrato (financiera). Se mantiene operativa por ser decisión técnica de la supervisión. |
| 5 | ACTA DE RECIBO PARCIAL No | Acta de recibo parcial | Operativa / acta de ejecución | 100 Gestión contractual / 100.4 Actas de ejecución de obra | Subserie propuesta | Ingeniero(a) | Operativa por regla expresa del usuario (actas parciales). Aunque sustente un pago, su función primaria es registrar la ejecución verificada (criterio de documentos mixtos, sección 3). No es pendiente ni candidata a edición financiera. |
| 6 | ACTA DE REINICIO DE INTERVENTORIA | Reinicio de interventoría | Operativa / acta de ejecución | 100 Gestión contractual / 100.5 Actas de ejecución de interventoría | Subserie propuesta | Ingeniero(a) | — |
| 7 | ACTA DE REINICIO DE OBRA | Reinicio de obra | Operativa / acta de ejecución | 100 Gestión contractual / 100.4 Actas de ejecución de obra | Subserie propuesta | Ingeniero(a) | — |
| 8 | ACTA DE SUSPENSION INTER | Suspensión de interventoría | Operativa / acta de ejecución | 100 Gestión contractual / 100.5 Actas de ejecución de interventoría | Subserie propuesta | Ingeniero(a) | [POR VERIFICAR] «INTER» se lee como interventoría; confirmar con la entidad. |
| 9 | ACTA DE SUSPENSION OBRA | Suspensión de obra | Operativa / acta de ejecución | 100 Gestión contractual / 100.4 Actas de ejecución de obra | Subserie propuesta | Ingeniero(a) | — |
| 10 | CONTRATO INTERVENTORIA  PROPIOS | Contrato de interventoría (recursos propios) | Jurídica / contrato | 100 Gestión contractual / 100.2 Interventoría | **Existe** en el cuadro de demostración | Personal jurídico; jefe de área correspondiente | El contrato es documento jurídico, pero su serie está en Gestión contractual (100), no en Gestión jurídica (200). La categoría (permisos) y la serie (archivo) son ejes distintos. |
| 11 | CONTRATO INTERVENTORIA REGALIAS | Contrato de interventoría (regalías) | Jurídica / contrato | 100 Gestión contractual / 100.2 Interventoría | **Existe** en el cuadro de demostración | Personal jurídico; jefe de área correspondiente | El origen de los recursos (regalías) va como subtipo, no como subserie propia. [POR VERIFICAR] si la entidad exige subserie aparte. |
| 12 | CONTRATO OBRA PROPIOS | Contrato de obra (recursos propios) | Jurídica / contrato | 100 Gestión contractual / 100.1 Contratos de obra | **Existe** en el cuadro de demostración | Personal jurídico; jefe de área correspondiente | Ver nota de la fila 10. |
| 13 | CONTRATO OBRA REGALIAS | Contrato de obra (regalías) | Jurídica / contrato | 100 Gestión contractual / 100.1 Contratos de obra | **Existe** en el cuadro de demostración | Personal jurídico; jefe de área correspondiente | Ver nota de la fila 11. |
| 14 | INFORME DE SUPERVISION PARCIAL | Informe de supervisión parcial | Operativa / informe | 100 Gestión contractual / 100.6 Informes de supervisión | Subserie propuesta | Ingeniero(a) (supervisor) | Lo manejan los ingenieros según la regla del usuario. |

### Conteo de control

| Categoría | Filas | Plantillas |
|---|---|---|
| Financiera | 1 | 1 |
| Jurídica | 4 | 10, 11, 12, 13 |
| Operativa | 9 | 2, 3, 4, 5, 6, 7, 8, 9, 14 |
| **Total** | **14** | |

| Serie / subserie | Filas | Estado |
|---|---|---|
| 100.1 Contratos de obra | 2 | Existe (demostración) |
| 100.2 Interventoría | 2 | Existe (demostración) |
| 100.4 Actas de ejecución de obra | 6 | Propuesta |
| 100.5 Actas de ejecución de interventoría | 2 | Propuesta |
| 100.6 Informes de supervisión | 1 | Propuesta |
| 300.3 Aprobación de precios unitarios no previstos | 1 | Propuesta |
| **Total** | **14** | |

## 3. Política por tipo documental [PROPUESTA]

Esta política aplica la regla del usuario (matriz de permisos de C3). No es un permiso ya implementado.

| Tipo | Criterio para clasificar | Quién edita [PROPUESTA] | Plantillas |
|---|---|---|---|
| Financiero | Su función primaria es fijar o aprobar un valor monetario. | Contadores, tesoreros y el jefe de área correspondiente. | 1 |
| Jurídico | Su función primaria es un contrato o modificar obligaciones contractuales. | Personal jurídico (y jefe de área correspondiente). | 10, 11, 12, 13 |
| Operativo | Su función primaria es registrar la ejecución técnica (inicio, reinicio, suspensión, cantidades, recibos parciales, supervisión). Lo manejan los ingenieros. | Ingenieros. | 2–9, 14 |

- [PROPUESTA] Criterio para documentos mixtos: se clasifica por función primaria, es decir, por el efecto para el que el documento está diseñado dentro del proceso, no por sus efectos secundarios. Si la regla expresa del usuario asigna un tipo, ese tipo prevalece. Ejemplo: el recibo parcial sustenta un pago, pero su función primaria es registrar la ejecución verificada: operativo.
- [POR VERIFICAR] Decisiones de la entidad que pueden cambiar la tabla: plantilla 1 (categoría, si pasa a jurídica su editor cambia a personal jurídico) y plantilla 4 (función primaria: técnica, operativa, o económica, financiera; en ese caso su serie pasa a 300).
- [PROPUESTA] La consulta de los documentos sigue abierta a todos los usuarios activos, como hoy; la edición se restringe por tipo (decisión abierta del prompt maestro, sección 3, C3).

## 4. Evidencia de verificación

### 4.1 Títulos y campos (inspección pasiva del contenedor OOXML)

- Método: lectura del contenedor ZIP de cada `.dotm` sin abrir Word ni ejecutar macros, y conteo de estructuras (controles de contenido, campos y etiquetas). No se copió texto, ni valores, ni datos personales. Solo se usaron los nombres de archivo y conteos.
- Resultado [CONFIRMADO]: los 14 archivos son contenedores ZIP válidos con `word/document.xml`. Ninguno contiene macros (`vbaProject.bin`) ni comentarios (`word/comments.xml`).
- Controles de contenido (`w:sdt`) por plantilla: entre 28 y 79. Campos heredados de Word (`w:fldSimple` o `w:instrText`): 2, solo en CONTRATO OBRA REGALIAS; 0 en las demás. Campos de formulario heredados: 0 en todas.
- Las plantillas de contrato (10–13) tienen estructuras de partes adicionales (18 partes XML frente a 15 en las actas). Esto solo sirve de referencia para C3 y no altera la clasificación.
- Campos genéricos: los campos de las plantillas son controles de contenido sin valores copiados. Ningún nombre de campo, de persona o de contrato aparece en este documento.

### 4.2 Conteo y unicidad

- [CONFIRMADO] 14 archivos `.dotm` en la carpeta de formatos; 14 nombres únicos; 14 filas en la tabla de la sección 2.
- [CONFIRMADO] Tipos documentales: 14 nombres únicos (no hay dos plantillas con el mismo tipo).
- [CONFIRMADO] Códigos de subseries propuestas (`100.4`, `100.5`, `100.6`, `300.3`) no existen en el cuadro de demostración ni en el CSV de ejemplo.
- [CONFIRMADO] Series y subseries usadas que sí existen (`100`, `100.1`, `100.2`, `300`) están en el cuadro de demostración.

### 4.3 Cotejo con el catálogo (ver sección 5 para el resultado)

## 5. Cotejo con catálogo y series

Cotejo hecho sobre las fuentes del repositorio: `apps/api/src/semilla/ccd-demo.ts` (cuadro de demostración) y `docs/ejemplos/cuadro-ejemplo.csv` (CSV ficticio).

| Código | Fuente | Uso en esta tabla |
|---|---|---|
| 100, 100.1, 100.2 | Demostración y CSV | Existentes |
| 100.3 | CSV (Contratos de suministro) | No usado |
| 200, 200.1 | Demostración | No usado |
| 200.2 | CSV (Procesos y tutelas) | No usado |
| 300, 300.1 | Demostración | 300 usado |
| 300.2 | CSV (Cuentas por pagar) | No usado; alternativa de la fila 5 |
| 400, 400.1 | Demostración | No usado |
| 400.2 | CSV (Correspondencia) | No usado |
| 500, 500.1 | CSV (Gestión ambiental y social, Licencias y permisos) | No usado |
| 100.4, 100.5, 100.6, 300.3 | Ninguna de las dos fuentes | Propuestas nuevas, sin colisión en las fuentes del proyecto |

- [CONFIRMADO] Ninguna propuesta colisiona con un código de las dos fuentes del proyecto (cuadro de demostración y CSV de ejemplo). No se verificó contra el CCD de la entidad, que no existe en el repositorio.
- [CONFIRMADO] El nombre de cada subserie propuesta no repite un nombre existente en el mismo nivel.

## 6. Decisiones

- **[PROPUESTA] Contratos como jurídicos, con serie en Gestión contractual.** La categoría controla quién edita; la serie controla dónde se archiva. Alternativa descartada: mover los contratos a Gestión jurídica (200): rompería la correspondencia con el cuadro de demostración, que ya ubica obra e interventoría en 100.
- **[PROPUESTA] Actas de ejecución en subseries propias (100.4 y 100.5), no en una sola.** El motivo es archivístico: cada acta se archiva bajo el objeto del contrato al que pertenece (obra o interventoría). No es un criterio de permisos: el editor de ambas subseries es ingeniería. Alternativa descartada: una sola subserie para todas las actas, que mezcla en un mismo grupo documental actas de dos objetos contractuales.
- **[PROPUESTA] Regalías como subtipo, no como subserie.** Evita duplicar subseries por fuente de recursos. Pendiente de confirmar con la entidad.
- **[DESCARTADO] Clasificar el recibo parcial como financiero** por el efecto de pago. La regla expresa del usuario lo asigna a operativo y su función primaria es registrar la ejecución (sección 3, documentos mixtos). No es pendiente.
- **[DESCARTADO] Copiar contenido de las plantillas** para verificar campos. Solo se usó la estructura del contenedor.

## 7. Pendientes para el usuario y la entidad

1. Validar las subseries propuestas (100.4, 100.5, 100.6, 300.3) con la encargada del archivo.
2. Decidir la categoría de las plantillas 1 y 4 (ver sección 3).
3. Confirmar si los contratos de regalías necesitan subserie propia (filas 11 y 13).
4. Confirmar que «INTER» en la plantilla 8 significa interventoría.
5. Cuando se carguen los tipos en la base: la importación del CCD (ADR-010) solo carga series y subseries; los tipos y sus permisos requieren la migración o semilla de C3, con su ADR.
