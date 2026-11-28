# Proyecto Génesis – Red Frontier

Proyecto final de Algoritmos Computacionales, Fundación Universitaria de Popayán.

**Integrantes:** Luis Ortiz, Kevin Corpus y Nelson Osorio.  
**Docente:** Andrés Felipe Arboleda Gaeth.  
**Lugar y fecha:** Popayán, Cauca, 27 de noviembre de 2026.

## ¿De qué trata el juego?

Proyecto Génesis es un videojuego de exploración y supervivencia en Marte. El jugador controla a un astronauta y coordina una flota de vehículos autónomos para conseguir recursos, construir un refugio y mantener la colonia en funcionamiento antes de que se agote el tiempo de la misión. Durante la partida aparecen obstáculos y amenazas que obligan a cambiar las rutas y las prioridades de trabajo.

El propósito del proyecto es mostrar cómo se pueden aplicar A*, Dijkstra, los grafos ponderados, las heurísticas y la recursividad a situaciones que ocurren dentro de un videojuego. También se incluye un laboratorio para comparar el comportamiento de los algoritmos.

## 1. Antes de empezar

- Tener Windows y un navegador como Chrome, Edge o Firefox.
- Instalar Node.js con npm desde [nodejs.org](https://nodejs.org/). Se recomienda Node.js 24 LTS, o una versión compatible con Vite 8. Si ya tienes una versión reciente que funciona, no necesitas reinstalarla.
- Tener conexión a Internet para descargar las dependencias la primera vez.

No es necesario instalar Python, Pygame ni utilizar una máquina virtual. Esta es la versión web del proyecto, desarrollada con TypeScript, React y Vite.

## 2. Descargar y preparar el proyecto

Si recibiste el proyecto como archivo ZIP, descomprímelo en una carpeta de tu computador. Si lo descargaste desde GitHub, puedes utilizar la opción **Code > Download ZIP** y descomprimirlo de la misma manera.

Abre la carpeta que contiene `package.json`, `index.html`, `src` y `public`. Puedes hacerlo desde el explorador de archivos o desde PyCharm. Abre una terminal de PowerShell en esa carpeta; no ejecutes los comandos desde `C:\Windows\System32`.

Comprueba que Node.js y npm estén disponibles:

```powershell
node --version
npm.cmd --version
```

Ambos comandos deben mostrar un número de versión.

## 3. Instalar las dependencias

Ejecuta lo siguiente dentro de la carpeta del proyecto:

```powershell
npm.cmd install
```

Si aparece el error `ERESOLVE` relacionado con Vite y esbuild, ejecuta estos dos comandos para corregir la incompatibilidad de la versión original:

```powershell
npm.cmd pkg set "devDependencies.esbuild=^0.28.0"
npm.cmd install
```

Este ajuste modifica `package.json`, no el código ni los gráficos del juego. Si el archivo ya tiene una versión compatible, no hace falta repetirlo.

Espera a que la instalación termine correctamente. Se creará la carpeta `node_modules`, que contiene las dependencias del proyecto. Este paso solo es necesario al preparar el proyecto por primera vez o cuando cambien las dependencias.

## 4. Iniciar el videojuego

En la misma terminal, ejecuta:

```powershell
npm.cmd run dev
```

Cuando Vite indique que el servidor está listo, abre [http://localhost:3000](http://localhost:3000) en el navegador. Si la terminal muestra otro puerto porque el 3000 está ocupado, utiliza la dirección que indique Vite.

También puedes abrir `INICIAR_WEB.bat` después de instalar correctamente las dependencias. No abras directamente `index.html` con doble clic, porque el proyecto necesita el servidor de desarrollo.

Deja la terminal abierta mientras juegas. Para detener el servidor, vuelve a PowerShell y presiona `Ctrl + C`.

## 5. Controles básicos

| Control | Acción |
| --- | --- |
| Flechas o WASD | Mover al astronauta. |
| Shift | Correr. |
| Arrastrar el ratón | Desplazar la cámara. |
| Rueda del ratón | Acercar o alejar el mapa. |
| R | Equipar o guardar el arma. |
| X | Disparar hacia el cursor con el arma equipada. |
| E | Investigar ruinas o extraer recursos manualmente. |
| Q | Utilizar botiquín o reparación rápida junto a un vehículo. |
| 1–4 / 5 | Seleccionar vehículos o astronauta. |
| Espacio | Centrar la cámara. |
| K | Mostrar u ocultar el panel de controles. |
| C / T / I | Construcción, fabricación e inventario. |
| N / J / H | Misiones, bitácora y grafo de dependencias. |
| F | Alternar entre A* y Dijkstra. |
| M | Cambiar el modo de coordinación. |
| B | Simular un bloqueo para observar la replanificación. |
| L | Abrir el laboratorio de algoritmos. |

Al iniciar una expedición, conviene leer las indicaciones del juego y familiarizarse con los vehículos antes de aumentar la dificultad.

## 6. Ejecutar las pruebas

Desde el menú principal se puede abrir la opción de pruebas de aceptación. También se puede ejecutar `EJECUTAR_PRUEBAS.bat` o utilizar el siguiente comando en PowerShell, después de instalar las dependencias:

```powershell
npx.cmd tsx -e "import { runAllAcceptanceTests } from './src/tests/acceptanceTests'; const res = runAllAcceptanceTests(); console.table(res); if (res.some(r => !r.passed)) process.exit(1);"
```

Para comparar A* y Dijkstra, entra al laboratorio del juego. Allí se pueden cambiar los escenarios, observar las búsquedas y consultar las métricas obtenidas. Los resultados pueden variar de un computador a otro, especialmente los tiempos de ejecución.

## 7. Si aparece algún error

| Error | Qué hacer |
| --- | --- |
| `npm` no se reconoce | Instalar Node.js y cerrar y volver a abrir la terminal. |
| `npm.ps1` está bloqueado | Utilizar `npm.cmd` en lugar de `npm`. No hace falta cambiar la seguridad de Windows. |
| `vite` no se reconoce | Ejecutar `npm.cmd install` y comprobar que termine sin errores. |
| `ERESOLVE` entre Vite y esbuild | Aplicar la corrección indicada en el paso 3. |
| No se encuentra `package.json` | Entrar a la carpeta correcta del proyecto. |
| No abre localhost | Comprobar que Vite sigue ejecutándose y usar el puerto indicado en la terminal. |

## 8. Organización del código

- `src/agents/`: coordinación y asignación de tareas de los vehículos.
- `src/algorithms/`: búsqueda de rutas, dependencias de construcción y experimentos.
- `src/world/`: generación del planeta y elementos gráficos del terreno.
- `src/systems/`: motor del juego, renderizado, niebla, sonido y guardado.
- `src/components/`: pantallas y controles de la interfaz.
- `src/tests/`: pruebas de aceptación.
- `src/assets/` y `public/`: imágenes y sonidos del videojuego.

La documentación técnica y los resultados experimentales se entregan junto con el código fuente. Si se incluyen en el repositorio, se recomienda guardarlos en `docs/` y `results/`, respectivamente.

Para distribuir el proyecto no es necesario incluir `node_modules`, ya que se puede volver a generar con npm. Se deben conservar los archivos de configuración, el código y todos los recursos gráficos y sonoros.
