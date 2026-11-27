# JARVIS para Windows

La interfaz gráfica incluye un núcleo animado, historial y botones de Pantallas, Ventanas y Ayuda.

## Descargar y abrir

1. Descarga [JARVIS para Windows de 64 bits](https://github.com/GTAlex1/Jarvis/actions/runs/45999092276/artifacts/15197661172) con tu sesión de GitHub iniciada.
2. Extrae el ZIP y abre `JARVIS.exe`. El ejecutable incluye Python.
3. Escribe `VSCode izquierda` y pulsa **Intro**.

Si el enlace ha caducado, consulta la última ejecución correcta de [Aplicación de Windows](https://github.com/GTAlex1/Jarvis/actions/workflows/windows.yml).

## Órdenes y atajos

| Orden | Resultado |
| --- | --- |
| `VSCode izquierda` o `vscode izquieda` | Coloca VS Code en la mitad izquierda. |
| `Visual Studio Code pantalla completa` | Maximiza VS Code. |
| `Chrome derecha monitor 2` | Coloca Chrome en la mitad derecha del monitor 2. |
| `maximiza el Explorador en la pantalla 2` | Maximiza el Explorador en el monitor 2. |

**Pantallas** muestra los identificadores. Si omites el monitor, se usa el principal. **Ventanas** lista los programas y títulos visibles. Si hay varias coincidencias, usa un título más específico.

Para dictar, abre la consola con `python jarvis.py`, pulsa Intro con la línea vacía y confirma con `s`. El dictado requiere Python y un motor de reconocimiento de voz en español compatible con System.Speech.

Consulta el [README](https://github.com/GTAlex1/Jarvis#readme) y la [guía de desarrollo](https://github.com/GTAlex1/Jarvis/blob/main/Guia.md).