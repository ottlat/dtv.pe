# DIRECTV Perú EPG

Proyecto independiente para generar exclusivamente la guía XMLTV de DIRECTV Perú.

## Fuente
- Guía oficial: https://www.directv.com.pe/guia/guia.aspx
- Endpoint de programación: `https://www.directv.com.pe/guia/guia.aspx/GetProgramming`
- Identificadores XMLTV: `directv.pe.*`
- Zona horaria de origen: America/Lima (UTC-05:00); XMLTV se publica en UTC (`+0000`).

## Archivos publicados
- `epg.xml`
- `epg.xml.gz`
- `validation.json`

## Actualización
GitHub Actions actualiza la guía cada tres horas y permite ejecución manual. La publicación se realiza en la rama `gh-pages`.

Este repositorio no importa ni ejecuta módulos de DIRECTV Colombia, Ecuador, Chile, Argentina o Uruguay. El repositorio de origen `ottlat/directv` no se modifica.
