[README.md](https://github.com/user-attachments/files/36552789/README.md)
# Planes de Trabajo – MVV Facility Services

App para armar planes de limpieza y mantenimiento (rutina diaria, PAL, PAM), registrar la ejecución e imprimir el plan y los registros en PDF. Sirve para clientes del GCBA y para clientes particulares.

## Instalación (misma arquitectura que las otras apps de MVV)

### 1. Planilla + Apps Script
1. Crear una planilla nueva en Google Sheets: **"MVV – Planes de Trabajo (BD)"**.
2. Menú **Extensiones → Apps Script**. Borrar lo que haya y pegar todo el contenido de `Code.gs`. Guardar.
3. **Implementar → Nueva implementación → Tipo: Aplicación web**
   - Ejecutar como: **Yo**
   - Quién tiene acceso: **Cualquier persona**
4. Autorizar y copiar la **URL de la aplicación web** (termina en `/exec`).
   Las hojas `SITIOS` y `EJECUCIONES` se crean solas con el primer guardado.

### 2. Página en GitHub Pages
1. Abrir `index.html` y, casi al principio del bloque `<script>`, pegar la URL:
   `const API_URL = 'https://script.google.com/macros/s/XXXX/exec';`
2. Crear el repositorio (ej. `PLANES-TRABAJO-MVV`), subir `index.html` y activar **Settings → Pages → Branch main / root**.
3. Link de la app: `https://valeevans.github.io/PLANES-TRABAJO-MVV/`

> Sin URL configurada la app funciona en **modo local** (guarda en el navegador): sirve para probar.

### Si se cambia el Code.gs
**Implementar → Administrar implementaciones → Editar → Versión: nueva**. Así se mantiene la misma URL.

## Uso
1. **Datos del sitio**: elegir GCBA o Particular y completar los datos. Año del plan, días de servicio por semana y horas productivas por operario (para la dotación estimada).
2. **Sectores y tareas**: agregar sectores por tipo. Cada tipo trae las tareas diarias y periódicas sugeridas; se editan, se desactivan o se agregan. En GCBA se carga la frecuencia mínima del pliego y la app marca si cumple.
3. **Equipos e instalaciones**: marcar las instalaciones y cargar el inventario. Cada instalación suma sus rutinas al PAM.
4. **Plan de trabajo**: rutina diaria, PAL, PAM (clic en los meses para reprogramar) y resumen de horas y dotación.
5. **Registro de ejecución**: carga diaria por sector y mensual de PAL/PAM, con cumplimiento por mes. Hay un link para que el personal registre desde el celular (solo ve esa pantalla).
6. **Imprimir / PDF**: plan completo, registro semanal de limpieza por sector y registro mensual de PAL/PAM en blanco para completar a mano.

**Respaldo:** en la pantalla inicial está el botón "Descargar respaldo" (archivo .json), que se puede volver a importar.
