# Contexto del proyecto: Anteproyecto ASIR — Entregable 3

Documento para retomar el trabajo en otra conversación. Responder siempre en **español**.

## Usuario y objetivo
- Guillermo Del Pino Salas, alumno de ASIR, IES Triana, curso 25/26.
- Proyecto: **«Atlas histórico 3D del Imperio español»** (anteproyecto «El Imperio Español en 3d»).
- Tarea: adaptar el anteproyecto al **Entregable 3 (Planificación y organización del proyecto)**. El enunciado del Entregable 3 no se ha adjuntado nunca; se trabaja con las instrucciones del usuario.
- Se entrega en Moodle (.docx / .pdf).

## Estado actual de los archivos
Rama de trabajo: `claude/serene-johnson-tle5vw` (no crear PR; commits con las líneas `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>` y `Claude-Session: https://claude.ai/code/session_01VFvgYNjhe1YLxdwyGqzq4P`).

Repositorio: `Guillermo1248/Imperio-Espa-ol-3d`, carpeta `entregable3/`:
- `Anteproyecto_Guillermo_Del_Pino_Salas_Entregable3.docx` y `.pdf` (**38 páginas**, última versión)
- `diagramas/`: `arquitectura`, `dependencias_*` (resumen, fases 1-2, 3, 4, 5, 6, completo), `diagrama_red.png/.svg` (alta resolución), `diagrama_red_original.png`, `modelo_er.png` (el aportado por el usuario), `tablero_kanban.png`, `estructura_jira.png`

El documento se genera con un script (docx-js) en el scratchpad de la sesión anterior (`build/build.js`, `tasks.js`); puede no existir en la nueva sesión. Si se pide un cambio, lo más fiable es editar el `.docx` o reconstruirlo.

## Contenido del documento (secciones)
Introducción · 1 Título · 2 Descripción · 3 Justificación · 4 Objetivos (específicos, 5 roles, alta disponibilidad) · 5 Lenguajes y tecnologías · 6 Prototipo de interfaz (11 figuras en cuadrícula, enlace Figma) · 7 Gestor de bases de datos (ER en página apaisada, tabla de entidades) · 8 Entornos de aplicación (equipos, red, software de desarrollo, pruebas, servicios, especificación técnica, direccionamiento IP, alta disponibilidad, **presupuesto**) · 9 Fases de desarrollo (apaisado: 6 fases, 47 tareas ATL-01…ATL-47, 266 h, tablas de tareas, cronograma con hitos, diagramas de dependencias Figs. 13-18) · 10 Módulos del ciclo · 11 Organización con Jira · 12 Repositorio GitHub · 13 Página web (GitHub Pages) · 14 Estado actual · 15 Anexos (I diagrama de red apaisado, II estructura de red Docker, III arquitectura) y bibliografía.

## Decisiones tomadas
- Periodos unificados: **1521, 1580, 1700, 1800**. Pie de página con el autor (no «Pablo Carrillo»).
- Calendario propuesto: semana 1 = lunes 02/11/2026, sin las semanas de Navidad (21/12 y 28/12); hasta 30/04/2027; fase 6 continua. Estado a 10/12/2026: Fase 2 en curso.
- Jira real: proyecto **SCRUM** «Mapa interactivo del Imperio Español» (no existe proyecto ATL); las tareas ATL-XX se relacionan con SCRUM-n en una tabla de correspondencia.
- Enlaces: GitHub `https://github.com/Guillermo1248/Imperio-Espa-ol-3d`; Pages `https://guillermo1248.github.io/Imperio-Espa-ol-3d/`; Figma `https://www.figma.com/design/rSUM20Z16YmAymHdj89t7w/Atlas-del-Imperio-espa%C3%B1ol?node-id=0-1&p=f`.
- Red: LAN 10.10.10.0/24 (router .1, servidor VPN .5, servidor Ubuntu .10, desarrollo .50, DHCP .100-.200); red Docker `atlas_net` 172.20.0.0/24 (Nginx .10, frontend .11, backend .20, BD .30, Prometheus .40, Grafana .41); VPN WireGuard 10.8.0.0/24, puerto 51820/UDP.
- **WireGuard** como VPN (no OpenVPN). **Let's Encrypt + Certbot** usados juntos (CA + cliente ACME).
- Servidor: Ubuntu Server 24.04, PostgreSQL 16 + PostGIS (imagen `postgis/postgis:16-3.4`), Flask, Nginx, Prometheus, Grafana, Restic. RPO 24 h, RTO 4 h.
- IP pública `203.0.113.10` y dominio `atlas.example.com` (valores de relleno, sin la palabra «provisional» en el texto).
- Software de desarrollo actualizado: Node.js 26 LTS, Python 3.14+, Flask 3.x, Docker Desktop + WSL 2 + Compose v2, ansible-core.
- Anexo IV (código Mermaid) eliminado. Modelo ER sustituido por el diagrama del usuario (14 tablas).
- Presupuesto: Claude Pro 20 USD/mes (≈ 18 €/mes) × 6 meses ≈ 108 €, dominio ≈ 12 €/año, resto software 0 € → **≈ 120 € en total**. Precios de memoria; revisar en las webs oficiales.
- Se compactó de 46 a 38 páginas (cuadrícula de figuras, márgenes, tablas más pequeñas).

## Pendiente / a revisar por el usuario
1. **Actualizar el índice en Word** (clic derecho → Actualizar campo) antes de subir a Moodle: los números de página cambian con cada versión.
2. **OpenRouter**: el usuario quiere usar OpenRouter para APIs gratuitas (https://openrouter.ai), pero no ha dicho para qué función. Preguntar si es (a) un asistente de consultas en el atlas desde el backend Flask, (b) solo mención en tecnologías, u (c) otra cosa. Nunca poner claves API en el documento.
3. Incoherencias señaladas y aún abiertas: la línea temporal del prototipo Figma muestra 1492/1898 (el plan usa 1521/1580/1700/1800); el DDL de Jira habla de siete tablas y el `init.sql` de tres periodos, frente a las 14 tablas del ER y el periodo 1800; el repositorio contiene un visor CesiumJS (1794) mientras el anteproyecto propone MapLibre.
4. Valores de relleno que conviene cambiar por los reales: IP pública, dominio, estado real de las tareas en Jira, URL de GitHub Pages (derivada, no verificada), precios.
5. El diagrama de red está en SVG/PNG, no en `.drawio` editable.
6. Tareas de Jira con nombres de plantilla (SCRUM-3 «Task 3», SCRUM-4 «Subtask 2.1») aparecen tal cual en el tablero; las columnas «En revisión o pruebas» y «Finalizado» pueden no existir en el flujo real de Jira.
