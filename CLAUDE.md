# Agenda · Control de unidades

Planificadores anuales de aula para las materias de Tecnología, curso 2026-27 (Almería, Andalucía). Páginas HTML autocontenidas, sin build, publicadas con GitHub Pages.

> Lee este archivo antes de tocar nada: recoge decisiones y avance para no tener que re-derivarlas (ahorro de tokens). Actualiza el **Registro de avance** al terminar cada sesión de trabajo.

## Estructura

```
index.html                     Portada: enlaces a los calendarios de cada grupo
calendarios/2bach-b-tei2.html  Tecnología e Ingeniería II · 2.º Bach B
CLAUDE.md                      Este archivo (contexto + avance)
README.md                      Descripción breve y enlace a Pages
```

Un calendario por grupo en `calendarios/<curso>-<grupo>-<materia>.html`. Futuro: `calendarios/general.html` que agregue todos los grupos.

## Fuentes (fuera del repo, en la carpeta padre «Registro undiades»)

- `Calendario Escolar Almería 26-27.pdf`: festivos y días no lectivos.
- `Horario Grupos Semanal_2026-27.pdf`: horario semanal del profesor (no subir: datos personales).
- `1BACH / 2BACH / 3ESO - Secuenciación Unidades.xlsx`: unidades, sesiones, saberes y CE.
- `Legislación/`: Órdenes de 30 de mayo (currículo).

No subir PDFs ni xlsx con nombres o datos personales.

## Datos del calendario escolar 2026-27 (ESO, Bach, FP)

- Inicio: martes 15 sep 2026. Fin general: martes 22 jun 2027.
- **Último día de clase de 2.º Bach en Andalucía: lunes 24 may 2027.**
- No lectivos: 9 oct, 12 oct, 30 oct, 2 nov, 7 dic, 8 dic, 23 dic, Navidad 24 dic-6 ene, 26 feb, 1 mar, Semana Santa 22-28 mar, 29 mar, 30 abr. (1 may es sábado.)
- Trimestres: T1 hasta 22 dic · T2 7 ene-19 mar · T3 desde 30 mar.

## Grupo: 2.º Bach B · Tecnología e Ingeniería II

- Clases: martes 11:45, miércoles 8:15, jueves 10:15, viernes 8:15 (4 h/semana).
- 126 sesiones disponibles hasta el 24 may.
- 7 unidades × 16 sesiones; **la sesión 16 es la propuesta de examen**. Presentación el 15 sep.
- Opcional (activado por defecto): 1 sesión de corrección y refuerzo tras cada examen.
- Huecos sobrantes: «Repaso 1.er trimestre» (hasta cerrar T1) y «Repaso final PEvAU» al final.

| UD | Nombre | Bloque · CE | Examen propuesto |
|---|---|---|---|
| U1 | Materiales y ensayos | B · CE 2.1 | mié 14 oct |
| U2 | Resolución de estructuras | C · CE 4.1 | vie 13 nov |
| U3 | Neumática (este curso sin hidráulica) | C · CE 4.3, 3.1, 1.1 | mié 16 dic |
| U4 | Circuitos digitales combinacionales | D · CE 4.5, 1.2 | mié 3 feb |
| U5 | Circuitos de corriente alterna | D · CE 4.4, 1.3 | vie 5 mar |
| U6 | Máquinas y motores térmicos. Circuitos frigoríficos | C · CE 4.2, 2.2, 6.1 | mar 13 abr |
| U7 | Sistemas automáticos de control | F · CE 5.1, 5.2 | jue 13 may |

## Decisiones de diseño

- Paleta «Mediterráneo» (elegida por el autor): U1 #ffd95a · U2 #ff9e7a · U3 #4fc3f7 · U4 #9fa8ff · U5 #f48fb1 · U6 #81c784 · U7 #4dd0c4. Casilla de sesión: tinte suave (22 %) + banda lateral de 5 px del color; examen en color pleno con borde oscuro. Nada de tonos ocres apagados.
- Vista mensual: chips «U3» (blanco) y «S5» (negro) arriba a la derecha; no repetir «unidad X sesión Y» en texto.
- Fines de semana en columnas estrechas; cabeceras L-V en banda verde (primary container M3).
- **Material Design 3 (2026-12-11, pedido por el autor):** semilla verde #1b6b45, superficies tonales (surface / surface-container), tipografía Roboto Flex (escala M3), top app bar fija que se eleva al desplazar (accesos «Ir a hoy» y «Ajustes»), riel de navegación en escritorio (≥840 px) y barra inferior en móvil con 4 destinos: Hoy · Curso · Calendario · Agenda. Contenido en tarjetas (radio 16), botones píldora (filled / tonal / text), chips de filtro para los meses, botones segmentados para el estado del diario, interruptor M3 para corrección y refuerzo, campos outlined, hoja lateral (escritorio) / hoja inferior con asa (móvil, ≤600 px) y snackbar. La paleta Mediterráneo de unidades y la lógica no cambian. Iconos SVG en línea (sin fuente de iconos).
- **Tarjetas de unidad (2026-12-11)** en lugar de la tabla «Unidades, fechas y examen» (contenedor `#tb`, función `renderUT`): esquinas redondeadas, franja superior del color de la unidad; cabecera U·bloque·sesiones, nombre y compartimentos (Competencias, Criterios de evaluación, Periodo, Examen) + barra de seguimiento del diario. Al pulsar se expande a fila completa (View Transitions) con Fechas, Currículo (bloque y CE con resumen corto, constantes `BLOQ` y `COMP`, pendientes de revisar con la Orden) y Seguimiento/entregas; botones «Propuesta de sesiones» y «Cerrar». Móvil: una tarjeta por fila, compartimentos 2×2.

## Diario de trabajo por unidad (propuesta de sesiones)

- Fuente: apps isoLab del autor, repo `PalerRip/isolab-apps` (https://palerrip.github.io/isolab-apps/). Rutas de cada app: `#teoria-N`, `#tipo-N`, `#relacion`, `#circuitos`, `#teoria-apuntes`.
- En la página: constante `PLAN[u] = {app, nota, s:[16 sesiones {t, teo, pra, rec:[[etiqueta, ruta]]}]}`. Se muestra en el panel del día («Propuesta de sesión» + «Pasar al diario»), en la vista mensual (título) y en el panel de unidad. **No hay listado largo en la página** (el autor lo quitó por extenso).
- **Redacción:** lenguaje natural, como si lo escribiera el profesor («Calculamos la dureza Vickers a partir de las dos diagonales…»). Ecuaciones sí; códigos de ejercicio de la app (VA, T1b01, f3…) y siglas sin explicar, no. Campos: «Teoría necesaria» (explicación general de 2-3 frases, sin datos muy específicos) y «En clase» (lista de viñetas con los tipos de ejercicio; `pra` es un array).
- **Panel de unidad** (se abre al pulsar la unidad en la cinta o en la tabla «Unidades, fechas y examen»): 16 sesiones plegadas (S·fecha·título), se despliegan al pulsar; «Desplegar todo»; «Descargar la propuesta» genera un HTML imprimible de la unidad; cada fecha abre el panel del día. Muestra barra de progreso y, por sesión, insignia de estado (Hecho/Parcial/No se dio/Perdida/Sin diario) y el texto del diario.
- **Tarjeta «Hoy»** (arriba): sesión de hoy o la próxima con su propuesta, botón para abrir el día y aviso si la clase anterior no tiene diario.
- **Criterio del autor (clave):** la materia se imparte orientada a la RESOLUCIÓN DE PROBLEMAS por falta de tiempo. No se da teoría descriptiva (qué es un compresor, válvulas, circuitos neumáticos…). En cada sesión solo la «teoría necesaria» para el tipo de ejercicio, explicada dentro del problema.
- **Hecho (1.er trimestre):**
  - U1 Ensayos (app materiales): tracción (σ, ε, Hooke/E, ¿deforma?, coef. seguridad, alargamiento/estricción, completos) S1-S7; Brinell S8-S9; Vickers S10-S11; Charpy (energía, resiliencia, ángulos, masa del martillo) S12-S13; relación, simulacro, examen.
  - U2 Estructuras (app estructuras, sin rutas hash): equilibrio del sólido rígido S1-S7 (momento de una fuerza, apoyos y DSL, barra+cable, jabalcón/polea, apoyos lisos/escalera, PAU); vigas isostáticas solo con cargas puntuales S8-S14 (reacciones, cortante, flector y Mmáx, varias cargas, voladizo empotrado, vigas con voladizo); simulacro, examen.
  - U3 Neumática (app fluidos, solo cálculo, nada de hidráulica ni circuitos): fuerzas S1-S5, consumo y condiciones normales S6-S8, dimensionado S9-S10, completos/varios cilindros/potencia S11-S13, relación, simulacro, examen.
- **Hecho (2.º y 3.er trimestre, según descripción del autor):**
  - U4 Digital (app digital, rutas `#teoria`, `#problemas`): qué es la electrónica digital, binario, tablas de verdad de 2-4 variables, puertas lógicas y sus tablas, del circuito a la función, canónica **solo en minitérminos**, enunciados, simplificación **solo con Karnaugh** (2-3 y 4 variables), implementación; completos de función, circuito y enunciado.
  - U5 Alterna (app alterna): complejos mínimos (binómica, polar/fasorial, operaciones), senoidal y fasor, R-L-C, impedancia y Ohm, RLC serie y paralelo, potencias P-Q-S, factor de potencia y su corrección, resonancia.
  - U6 Termo (app termo, `#teoria-1..11`, `#tipo-1..3`): tres tipos de problema: energía de combustibles (S1-S3), máquinas térmicas motor/frigorífico/bomba de calor con rendimiento, eficiencia y Carnot (S4-S8), parámetros del motor: cilindrada, cámara de combustión, ciclos (S9-S11).
  - U7 Bloques (app bloques, `#tipo-1..4` = reducción, relaciones entre señales, cálculo con valores, lazo abierto/cerrado; `#reductor`): sistema de control, lazo abierto/cerrado, elementos (transductores, sensores, comparador, controlador, actuador), sistemas reales; álgebra de bloques; cálculos con sistemas sencillos y unidades de parámetros.
- Rutas de Ensayos: `#teoria-b1..b4`, `#tipo-T1..T4`.
- «Pasar al diario» (panel del día): copia la propuesta de esa sesión al texto del diario de la sesión, para editarlo después.

## Cómo funciona la página

- Todo se calcula en JS a partir de: festivos (`H`), días de clase (`CLASS`), fecha fin (`cfg.fin`), sesiones perdidas y overrides de examen.
- Vistas: «Curso completo» (10 meses) o un mes en grande (pestañas).
- Al pulsar un día se abre un panel: diario de sesión (Hecho/Parcial/No se dio + texto), examen (poner/quitar/volver a propuesto), sesión perdida (desplaza las siguientes), entregas y anotaciones (Entrega, Grupo interactivo, Actividad/excursión, Nota).
- Agenda cronológica y exportación/importación JSON.

### Modelo de datos (formato `control-unidades/1`)

```json
{
  "formato": "control-unidades/1",
  "grupo": {"id": "2BACH-B", "curso": "2.º Bach B", "materia": "...", "horario": [{"dia": "martes", "hora": "11:45"}]},
  "cfg": {"fin": "2027-05-24", "rc": true, "ex": {"3": "2026-12-18", "5": "none"}},
  "dias": {
    "2026-12-09": {"perdida": "", "diario": {"estado": "hecho", "texto": "..."}, "ev": [{"id": "x1", "tipo": "entrega", "texto": "..."}]}
  }
}
```

`cfg.ex[u]`: `"auto"` (sesión 16), `"none"` o fecha `YYYY-MM-DD`.

### Almacenamiento

- **Decisión del autor (2026-12-09): los diarios se escriben en el visor de Claude** (artifact, https://claude.ai/artifact/N5CZtQ5ojZHgFe6JTa3eAb). La copia de GitHub Pages es de consulta y lo avisa en la cabecera.

- **GitHub Pages / archivo local:** `localStorage` con clave `ctrl-unidades:<grupo>` (solo ese navegador). Copia de seguridad con «Copiar datos» (JSON).
- **Artifact de Claude** (slug `aaa603ee-8b07-45b7-800e-77e6a582a9c0`): capability `db`, documentos `grupos/<id>` (cfg) y `grupos/<id>/dias/<fecha>`.
- El calendario general leerá el JSON de cada grupo (mismo formato).

## Pendiente / ideas

- Calendarios de 3.º ESO (TyD, A/B/C), 1.º Bach C (TeI I) y Ámbito Práctico, con el mismo modelo.
- Calendario general que agregue todos los grupos.
- Decidir ubicación definitiva de la carpeta «Control de unidades».

## Registro de avance

- **2026-12-09** · Creado el calendario de TeI II 2.º Bach B: secuenciación de 7 UD con colores, examen propuesto, cinta anual, tabla. Añadidos: cuadrícula con fines de semana estrechos, panel por día (diario, examen, sesión perdida, entregas/notas), vista mensual en grande, agenda, JSON. Fin de 2.º Bach fijado al 24 may. Repo `Agenda` creado y publicado en GitHub Pages.
- **2026-12-09** · Paleta Mediterráneo, chips U/S en vista mensual y diario de trabajo de U3 Neumática basado en Fluid isoLab (sin hidráulica).
- **2026-12-09** · Diarios reorientados a resolución de problemas: U1 Ensayos, U2 Estructuras y U3 Neumática (sin circuitos ni teoría de compresores).
- **2026-12-09** · Propuestas reescritas en lenguaje natural sin códigos; la cinta anual abre la propuesta de cada unidad.
- **2026-12-09** · Teoría explicada de forma general y «En clase» como lista de tipos de ejercicio.
- **2026-12-09** · Diarios de U4 Digital, U5 Alterna, U6 Térmicas y U7 Control según la descripción del autor: las 7 unidades tienen propuesta.
- **2026-12-09** · Quitado el listado largo «Diario de trabajo»; propuesta en panel de unidad plegable con descarga.
- **2026-12-09** · Tarjeta «Hoy» y propuesta frente a realidad (estado y diario) en el panel de unidad.
- **2026-12-09** · Decidido: diarios en el visor de Claude; Pages muestra aviso con enlace.
- **2026-12-11** · Rediseño con Material Design 3 (navegación por secciones, tarjetas, hoja inferior en móvil, ajustes en tarjeta propia) en calendario, portada y artifact.
- **2026-12-11** · Tabla de unidades sustituida por tarjetas compartimentadas y desplegables.
