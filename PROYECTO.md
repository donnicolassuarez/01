# PROYECTO — estado y registro

## Objetivo
Sistema para investigar y producir documentos académicos (docx, xlsx,
prompts de diapositivas) que complete cada encargo de principio a fin,
no entregue nada sin verificar y se ajuste de pregrado a
postdoctorado.

## Estado al 2026-11-10
| Pieza | Estado |
|---|---|
| Reglas consolidadas (`reglas/CLAUDE.md`) | Instaladas en `~/.claude` |
| Cinco subagentes (`agents/`) | Instalados; sin probar con un encargo real |
| Skill niveles-academicos | Instalada |
| `verificar_referencias.py` | Probado: 2 reales halladas, 1 inventada detectada |
| Capas 1 y 2 (herramientas y controles) | Por construir; ver `docs/plan_construccion.md` |
| Capas 3 y 4 (skills por tipo y método, banco de pruebas) | Por construir; requieren insumos del usuario |

## Decisiones tomadas
- 2026-11-09: plataforma Claude Code; director más subagentes y
  verificador independiente.
- 2026-11-09: agentes a nivel de usuario (`~/.claude/agents`) para que
  carguen desde cualquier carpeta.
- 2026-11-09: una sola pregunta de alcance al inicio; docx por código.
- 2026-11-09: el nivel es parámetro del encargo; pregrado si no se
  indica. Revisor obligatorio de maestría hacia arriba.
- 2026-11-10: este repositorio es la fuente; se instala con
  `instalar.ps1`. La construcción sigue en Claude Code.
- 2026-11-29: idioma de fuentes: español como preferencia principal en
  todos los niveles; inglés en segundo nivel, con textos en español que
  lo citen o discutan.
- 2026-11-29: skill de verificación de .docx reescrita para python-docx
  (formato por defecto), con medición de páginas renderizadas.
- 2026-11-29: verificador y revisor reciben `Write` para escribir sus
  informes obligatorios.
- 2026-11-29: verificar_referencias.py informa las referencias omitidas
  y acepta un archivo de comprobación manual para libros y leyes.
- 2026-11-29: instalar.ps1 copia `RTK.md` junto con `CLAUDE.md`, con
  respaldo del existente.
- 2026-11-29: la fuente de referencias es `biblioteca/referencias.md`,
  fuera del repositorio y independiente de Zotero, que queda opcional.
  Cada obra tiene una clave fija (autor, año y letra). El texto cita con
  marcadores `[[cita:clave]]` y `cruzar_citas.py` compara claves en vez
  de interpretar prosa. Pendiente de aprobación: redactor.md y el
  productor, que convierten los marcadores en APA desde la biblioteca.

## Sin resolver
- Trabajos "para jota": ¿mismas normas que Don Nico o las suyas?
- Modelo por defecto en `settings.json` sigue en Haiku.
- Retiro del ecosistema de Jota, plugins y skills duplicadas: después
  de la primera prueba real.
