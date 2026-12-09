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
- Fines de semana en columnas estrechas; cabeceras L-V en banda verde.

## Diario de trabajo por unidad (propuesta de sesiones)

- Fuente: apps isoLab del autor, repo `PalerRip/isolab-apps` (https://palerrip.github.io/isolab-apps/). Rutas de cada app: `#teoria-N`, `#tipo-N`, `#relacion`, `#circuitos`, `#teoria-apuntes`.
- En la página: constante `PLAN[u] = {app, nota, s:[16 sesiones {t, teo, pra, rec:[[etiqueta, ruta]]}]}`. Se muestra en el panel del día («Propuesta de sesión» + «Pasar al diario»), en la vista mensual (título) y en la sección «Diario de trabajo».
- Criterio: en unidades muy extensas (neumática, alterna, bloques) teoría general y breve en cada sesión, seguida de ejercicios de la app.
- **Hecho: U3 Neumática** (Fluid isoLab, solo dominio neumático; nunca términos de hidráulica): S1-S9 cálculo (presión, cilindro, fuerzas, muelle, consumo, Boyle y condiciones normales, dimensionado, compresores, método), S10-S14 circuitos (simbología, válvulas, n1-n9, PAU p1-p19), S15 simulacro, S16 examen.
- Pendiente: U1, U2, U4, U5, U6, U7 con el mismo formato (apps materiales, estructuras, digital, alterna, termo, bloques).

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
