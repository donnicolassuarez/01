---
name: verificar-docx-generado
description: Usar SIEMPRE antes de entregar cualquier .docx generado con python-docx (formato por defecto de este repositorio) o con la librería docx de npm. Mide el archivo final real: estilos de título, saltos de página, formato del cuerpo, integridad del zip y páginas renderizadas.
---

# Verificar .docx antes de entregar

## Por qué existe esta skill

El código que genera un documento no es el documento. Un `.docx` es un
artefacto propio: puede haberse generado antes de una corrección, o el
script puede hacer algo distinto de lo que se cree. Por eso se mide el
archivo final, nunca el script ni la memoria de lo que se hizo.

## Regla

No declarar "listo" ni entregar un `.docx` sin correr los controles de
esta skill sobre ese archivo y mostrar los valores medidos. Si algo no
se puede medir, decirlo con la causa.

## Controles con python-docx (formato por defecto)

Ejecutar sobre el archivo final, con `RUTA` apuntando a él:

```python
import zipfile
from docx import Document

RUTA = "ARCHIVO.docx"
doc = Document(RUTA)

# 1. Títulos con estilo real (Heading 1/2/3 o Título 1/2/3), no texto en negrita
titulos = [p for p in doc.paragraphs
           if p.style.name.lower().startswith(("heading", "título", "titulo"))]
print("títulos con estilo real:", len(titulos))
print("niveles usados:", sorted({p.style.name for p in titulos}))

# 2. Saltos de página: cada uno debe tener motivo (portada, índice, sección)
xml = zipfile.ZipFile(RUTA).read("word/document.xml").decode("utf-8")
print("saltos de página en el XML:", xml.count('w:type="page"'))

# 3. Cuerpo: fuente, tamaño e interlineado de los párrafos que no son títulos
no_titulos = [p for p in doc.paragraphs if p not in titulos and p.text.strip()]
print("tamaños de fuente en el cuerpo:",
      {r.font.size.pt if r.font.size else None
       for p in no_titulos for r in p.runs})
print("interlineados en el cuerpo:",
      {p.paragraph_format.line_spacing for p in no_titulos})
print("alineaciones en el cuerpo:",
      {p.alignment for p in no_titulos})

# 4. Integridad del zip
print("zip ok:", zipfile.ZipFile(RUTA).testzip() is None)
```

Criterios de aprobación (los del trabajo, no los de este repositorio):
- Todos los títulos usan estilos de título reales y un solo esquema de espaciado.
- Cada salto de página tiene un motivo estructural.
- Tamaños, interlineado y alineación coinciden con el formato que indique el encargo o con la edición APA pedida. Sin indicación, este criterio no se aprueba.
- El zip está íntegro.

## Controles con la librería docx de npm (solo si el archivo se generó con npm)

```bash
python -c "
import zipfile, re
z = zipfile.ZipFile('ARCHIVO.docx')
x = z.read('word/document.xml').decode('utf-8')
print('saltos de pagina:', x.count('<w:br w:type=\"page\"/>'))
print('zip ok:', z.testzip() is None)
"
```

Revisar a mano los espaciados de los títulos en el XML, porque el patrón
depende del generador.

## Medir páginas renderizadas (obligatorio para la extensión)

LibreOffice no está en el PATH en el equipo del usuario. Invocarlo por
ruta completa:

```python
import subprocess, tempfile, fitz  # PyMuPDF
SOFFICE = r"C:\Program Files\LibreOffice\program\soffice.exe"
TMP = tempfile.mkdtemp()
subprocess.run([SOFFICE, "--headless", "--convert-to", "pdf", "--outdir", TMP, RUTA],
               check=True)
pdf = TMP + "/" + RUTA.rsplit("/", 1)[-1].replace(".docx", ".pdf")
print("páginas:", fitz.open(pdf).page_count)
```

El total de páginas pedido incluye portada y referencias.

## Antes de decir "listo"

Informar en el chat: ruta del archivo, valores medidos de cada control,
número de páginas renderizadas y cualquier control que no se pudo
ejecutar, con su causa.
