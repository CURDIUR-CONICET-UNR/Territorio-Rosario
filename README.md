# Rosario V6
Abrir index.html directamente con Chrome/Firefox/Edge actualizado. Los datos se cargan con scripts clásicos comprimidos en data/ (no fetch ni selector manual). Mantener la carpeta data al lado de index.html. Para GitHub Pages publicar ambas cosas. Internet necesario para bibliotecas CDN, Montserrat y Esri.
Nuevas capas: límites, parcelas, RENABAP recortado al ámbito de estudio por intersección, espacios verdes, arbolado y tres vistas de Deep Learning. Las capas adicionales se cargan al activarlas; los indicadores zonales existentes se precargan. Consulta puntual: ⓘ, tolerancia de 12 px para puntos. SVF 0–1 (valores ligeramente superiores se muestran en última clase); personas_NS es conteo de detecciones, no aforo; vegetacion_sn = vegetacion_NS_pct > 0. Los indicadores zonales originales se mantienen; las capas nuevas son de visualización y consulta. Arbolado: selección de atributos relevantes. Parcelas: dos multipolígonos originales.

## V7
- Límites separados por TIPO: ciudad (1), distritos (6), vecinales (48). Etiquetas NOMBRE; ciudad rotulada Rosario. Contornos sin relleno y etiquetas en puntos interiores de la pieza mayor.
- Paneles mutuamente excluyentes. Estadísticas permite dibujar o elegir una fuente poligonal, activarla automáticamente y seleccionar por clic (si se superponen, se toma la de menor superficie) o por nombre en fuentes de hasta 1000 entidades. También admite GeoJSON importados con polígonos.
- La selección se copia en azul sin modificar la fuente. Se exporta junto con las geometrías dibujadas. Los cálculos admiten MultiPolygon y conservan los métodos de V6.
- Reemplazar proyecto completo, o index.html y los tres archivos nuevos data/ciudad.json.js, data/distritos.json.js, data/vecinales.json.js.

## V8 – Descarga de capas
En el menú de tres puntos de cada capa activa, seleccionar Descargar capa. Vectores: GeoJSON EPSG:4326 (datos publicados en el visor). Rásteres: GeoTIFF con la matriz numérica del visor, CRS y resolución propios; NDVI > 0,40: máscara 0/1, NoData 255. Las tres capas Deep Learning comparten los atributos del mismo dataset. Los archivos TIFF se encuentran en downloads/. Conservar esa carpeta al publicar.
