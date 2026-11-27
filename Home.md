# JARVIS para Windows

## Inicio rápido

1. Descarga el [repositorio](https://github.com/GTAlex1/Jarvis) y extrae el ZIP.
2. En Windows 10 u 11, abre `Abrir-Jarvis.cmd`. Necesitas Python 3.10 o posterior con Tcl/Tk.
3. Escribe «Mueve la pestaña VSCode a la mitad izquierda de la pantalla 1» y pulsa Intro.

Si PowerShell no reconoce `py`, prueba `python --version`. Si muestra una versión compatible, puedes ejecutar `python jarvis_gui.py`. Si tampoco funciona, instala [Python para Windows](https://www.python.org/downloads/windows/) y abre de nuevo la terminal.

## Comandos

- **Pantallas** muestra los monitores detectados.
- **Ventanas** muestra los títulos de las ventanas visibles. Usa un título más específico si hay varias coincidencias.
- **Ayuda** muestra ejemplos. Puedes pedir la mitad izquierda o derecha. Si omites el monitor, se usa el principal.
- **Salir** cierra JARVIS.

Para usar el micrófono, abre la consola con `python jarvis.py` y pulsa Intro con la línea vacía. El dictado depende del reconocimiento en español de Windows.

Consulta la [guía de desarrollo](https://github.com/GTAlex1/Jarvis/blob/main/Guia.md) para resolver problemas y añadir comandos.