# 03 · Extensión de Claude Code en VS Code / Cursor

## Terminal vs. interfaz visual
- La documentación oficial recomienda trabajar en la **terminal**: las actualizaciones y funcionalidades nuevas llegan primero (y a veces solo) a la línea de comandos.
- La interfaz visual de la extensión no tiene todas las funcionalidades. Probar ambas y quedarse con la que mejor encaje.
- La extensión es **opcional**: el curso se trabaja principalmente en consola.

## Instalación
- Hay una extensión para **Visual Studio Code** y otra para **Cursor** (enlace en la documentación oficial).
- Abrir la carpeta de trabajo (`01-first-code`) en el editor y aceptar *"Trust the authors"*.
- Con un archivo abierto (p. ej. `index.html`) aparece el **icono de Claude Code** en la barra del editor.
- Alternativa: paleta de comandos → `Claude Code` → *Focus in* (equivale a pulsar el icono).
- Cada vez que se pulsa el icono se crea **otra instancia/sesión** (como tener varias terminales).

## Autenticación
- Si al enviar `ping` no responde, pedirá autenticación.
- Se fuerza con el comando `/login` → elegir *Claude subscription* → autorizar en el navegador → vuelve al editor.
- Se pueden arrastrar archivos (imágenes) a la ventana; en la terminal también funciona.

## Usar Claude Code como terminal (recomendado por el instructor)
- *Settings* de VS Code → buscar `Claude Code` → activar la opción **usar Claude Code como terminal** ("use terminal").
- Efecto: al pulsar el icono se lanza `claude` en una terminal en lugar de la interfaz visual.
- Es una **preferencia personal**, no obligatoria.
- Alternativa: abrir la terminal integrada con `` Ctrl + ` `` y escribir `claude`.

## Integración con el IDE: `/ide`
- Desde la terminal (de VS Code o externa como Warp) escribir `/ide` → seleccionar *Visual Studio Code*.
- Claude pasa a **ver tu selección** del editor (aparece "N líneas seleccionadas" abajo), así puedes pedir cosas sobre ese código directamente.
- Funciona también desde una terminal fuera del editor (`cd` a la carpeta → `claude` → `/ide`).
- **Ojo:** al conectar el IDE en una terminal se **desconecta la otra**. Usar solo una a la vez (posible bug o comportamiento normal, no confirmado).

## Permisos al editar
- Claude muestra los cambios y pregunta si aplicarlos en el archivo.
- Opción de **aceptar todo durante la sesión** (sesión = la instancia de Claude Code abierta; otra instancia = otra sesión).
- Revisar siempre los cambios antes de aceptar.

## Detalles a recordar
- Si el archivo está abierto con **ediciones sin guardar** en el editor, los cambios de Claude pueden no aplicarse: cerrar y reabrir el archivo.
- Vigilar el **modelo activo** al arrancar (puede estar en Opus/Max según la sesión) para no gastar tokens de más; ver [02 · Consumo y precios](02-consumo-precios.md).
