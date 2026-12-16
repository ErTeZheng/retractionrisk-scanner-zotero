# RetractionRisk Scanner for Zotero

[English](../#english) · [简体中文](../#简体中文) · [日本語](../#日本語) · [Español](../#español) · [Français](../#français) · [Deutsch](../#deutsch)

Consulta el estado de retractación, comentarios de PubPeer, menciones negativas en X y Bluesky e indicadores de color dentro de Zotero.

### Instalación

> **Para actualizar, instala el nuevo archivo .xpi sobre la versión actual. No desinstales primero la versión anterior.**

Descarga el archivo .xpi más reciente en Releases. En Zotero abre Tools → Plugins, pulsa el engranaje y selecciona Install Add-on From File. Los archivos Source code de GitHub no sirven para instalar el complemento.

### Colores

| Color | Señal |
| --- | --- |
| Rojo oscuro | Retractación o expresión de preocupación. |
| Rojo | Comentarios en PubPeer y menciones negativas en redes, o mención de un investigador de integridad científica. |
| Amarillo | Comentarios en PubPeer o al menos 50 menciones negativas combinadas en X y Bluesky. |
| Gris | Ningún umbral alcanzado. |

Rojo tiene prioridad sobre amarillo. Se mantienen las exclusiones de la lista permitida y de noticias/editoriales; los datos desconocidos se indican aparte.

Las críticas son señales para revisar; no demuestran mala conducta ni justifican por sí solas una retractación.

### Compatibilidad

El paquete permite Zotero 7–10.

### Datos

Las consultas envían el DOI al sitio web, PubPeer y OpenAlex. No se suben PDF, notas ni la biblioteca completa.

### Repositorio

Este repositorio ofrece documentación y paquetes de instalación.
