# JARVIS para Windows

La interfaz gráfica incluye un núcleo animado, historial y botones de Aplicaciones, Ventanas, Pantallas y Ayuda.

## Descargar y abrir

1. Abre [Aplicación de Windows](https://github.com/GTAlex1/Jarvis/actions/workflows/windows.yml) con tu sesión iniciada y descarga **JARVIS-Windows-x64** desde **Artifacts** en la última ejecución correcta.
2. Extrae el ZIP y abre `JARVIS.exe`. El ejecutable incluye Python.
3. Escribe `VSCode izquierda` y pulsa **Intro**.

## Órdenes y atajos

| Orden | Resultado |
| --- | --- |
| `abre VSCode` | Solicita a Windows abrir Visual Studio Code desde el menú Inicio. |
| `minimiza Chrome` | Minimiza las ventanas abiertas de Chrome. |
| `aplicaciones` | Lista las aplicaciones que ofrece Windows en el menú Inicio. |
| `VSCode izquierda` o `vscode izquieda` | Coloca VS Code en la mitad izquierda. |
| `Visual Studio Code pantalla completa` | Maximiza VS Code. |
| `Chrome derecha monitor 2` | Coloca Chrome en la mitad derecha del monitor 2. |
| `maximiza el Explorador en la pantalla 2` | Maximiza el Explorador en el monitor 2. |

**Pantallas** muestra los identificadores. Si omites el monitor, se usa el principal. **Ventanas** lista los programas y títulos visibles. Si hay varias coincidencias, usa un título más específico.

Para dictar, abre la consola con `python jarvis.py`, pulsa Intro con la línea vacía y confirma con `s`. El dictado requiere Python y un motor de reconocimiento de voz en español compatible con System.Speech.

Consulta el [README](https://github.com/GTAlex1/Jarvis#readme) y la [guía de desarrollo](https://github.com/GTAlex1/Jarvis/blob/main/Guia.md).