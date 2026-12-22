# CELLCOM PC OPTIMIZER

**Professional Windows Engineering Suite** — Cellcom Technology · [www.cellcomweb.com.ar](https://www.cellcomweb.com.ar)

Suite de diagnóstico, auditoría y mantenimiento para Windows 10 y 11 (x64), pensada para el servicio técnico. Muestra el estado real del equipo con la fuente de cada dato, y todo cambio pasa por vista previa, consentimiento, respaldo, verificación y reversión.

![Panel de CELLCOM PC OPTIMIZER](/docs/capturas/panel.PNG)

> **Principios:** el diagnóstico es de solo lectura · ningún número es estimado · sin dato confiable se muestra «No disponible» · nunca desactiva Defender, el firewall, Windows Update ni la recuperación · no toca documentos, fotos, descargas ni datos de navegación · sin telemetría.

---

## Descarga

En [Releases](https://github.com/Sabalero23/cellcompcoptimizer/releases):

| Archivo | Para qué |
|---|---|
| `CellcomPCOptimizer-Setup-vX.Y.Z.exe` | **Instalador** (recomendado). En español, x64, para todos los usuarios o solo para el actual. |
| `CellcomPCOptimizer-vX.Y.Z-win-x64-portable.zip` | **Portable**: se descomprime y se usa, sin instalar. |
| `CellcomPCOptimizer-vX.Y.Z-win-x64.zip` | Paquete que usa el actualizador de la app. |
| `SHA256SUMS.txt` | Hash SHA-256 de cada archivo, para verificar la descarga. |

No hace falta tener .NET instalado: la app incluye todo lo necesario.

> **Aviso de Windows SmartScreen:** la app todavía no tiene firma digital, así que al instalarla Windows muestra «Windows protegió su PC». Se continúa con **Más información → Ejecutar de todos modos**. Ver [docs/FIRMA_DE_CODIGO.md](docs/FIRMA_DE_CODIGO.md).

## Requisitos
- Windows 11 o Windows 10 22H2, de 64 bits (x64). Detalle en [docs/VERSIONES_SOPORTADAS.md](docs/VERSIONES_SOPORTADAS.md).
- La app abre sin permisos de administrador. Las funciones que los necesitan los piden en el momento o ofrecen **Reiniciar como administrador**.

## Módulos

| Página | Qué hace | ¿Modifica algo? |
|---|---|---|
| **Panel** | Estado del equipo: CPU, memoria, disco, tiempo encendido, programas, servicios y alertas. | No |
| **Inventario** | Programas, apps de la Store, drivers, runtimes y portables, con firma digital, origen (solo con evidencia), ficha, comparación entre escaneos y exportación CSV/JSON. | No |
| **Servicios** | Estado, tipo de inicio, dependencias y eventos de cada servicio. | Solo servicios de terceros (reversible). Los de Windows están protegidos. |
| **Arranque y tareas** | Programas que abren al iniciar sesión y tareas programadas. | Habilitar o deshabilitar (reversible). |
| **Rendimiento** | Tiempos de arranque y apagado medidos por Windows, demoras que Windows registró, comparación antes/después de cada cambio, procesos por CPU y memoria, discos y plan de energía. | Solo el plan de energía (reversible). |
| **Limpieza** | Temporales, informes de errores, miniaturas, volcados de memoria y cachés de navegadores. | Mueve a una **cuarentena** restaurable. Vaciarla es definitivo y es lo que libera espacio. |
| **Desinstalar** | Desinstala con el desinstalador oficial (o quita apps de la Store) y después informa los restos con evidencia. | Sí (no reversible; ofrece punto de restauración). |
| **Seguridad** | Antivirus, firewall, Windows Update, recuperación, UAC, Secure Boot y BitLocker. | No. Lleva a la página de Windows donde se resuelve. |
| **Reparación** | DISM, SFC y CHKDSK con progreso, resultado explicado y log completo. | Sí, con consentimiento y punto de restauración opcional. |
| **Registro** | Referencias a archivos que ya no existen. | No. Solo informa. |
| **Auditoría** | Línea de tiempo del equipo (arranques, apagados inesperados, actualizaciones, drivers, programas) con la cobertura real de cada fuente. | No |
| **Informes** | Informes para el cliente o el taller en PDF, HTML, CSV o JSON, con fuentes, limitaciones y opción de anonimizar. | No |
| **Diagnóstico** | Todos los datos del análisis con su fuente. | No |
| **Historial** | Cambios aplicados con su resultado y botón **Revertir**, y auditoría de todas las acciones. | Revertir |
| **Configuración** | Tema, modo (Inteligente o Profesional) y búsqueda de actualizaciones. | Solo ajustes de la app |

**Modo Inteligente:** lenguaje simple, resúmenes y recomendaciones explicadas. **Modo Profesional:** rutas, IDs, firmas, eventos y fuente técnica de cada dato. Los dos usan los mismos motores y controles de seguridad.

## Capturas

Tomadas en un HP Pavilion dv5 con Windows 10 22H2, con la app abierta como administrador.

| | |
|---|---|
| **Inventario**: programas, apps, drivers y runtimes con firma digital y origen. | **Servicios**: los de Windows quedan protegidos; los de terceros se ajustan con vista previa. |
| ![Inventario](/docs/capturas/inventario.PNG) | ![Servicios](/docs/capturas/servicios.PNG) |
| **Arranque y tareas**: qué abre al iniciar sesión, con su editor y ámbito. | **Rendimiento**: mediciones reales y recomendaciones con evidencia. |
| ![Arranque y tareas](/docs/capturas/arranque-y-tareas.PNG) | ![Rendimiento](/docs/capturas/rendimiento.PNG) |
| **Limpieza**: solo ubicaciones documentadas; nada se borra directo, va a la cuarentena. | **Desinstalar**: con el desinstalador oficial y detección de restos. |
| ![Limpieza](/docs/capturas/limpieza.PNG) | ![Desinstalar](/docs/capturas/desinstalar.PNG) |
| **Seguridad**: estado de las protecciones, con la fuente de cada dato. | **Reparación**: DISM, SFC y CHKDSK con progreso y resultado explicado. |
| ![Seguridad](/docs/capturas/seguridad.PNG) | ![Reparación](/docs/capturas/reparacion.PNG) |
| **Informes**: PDF, HTML, CSV o JSON para el cliente o el taller. | **Historial**: todo lo que hizo la app, con fecha, usuario y resultado. |
| ![Informes](/docs/capturas/informes.PNG) | ![Historial](/docs/capturas/historial.PNG) |

## Motor de Cambios Seguros
Todo cambio sigue el mismo camino: análisis → simulación → vista previa exacta (riesgo y reversibilidad) → respaldo → consentimiento («Entiendo los cambios») → ejecución → verificación → auditoría → reversión si es posible. Solo se aceptan operaciones de una lista blanca, y cada una se vuelve a validar al ejecutarse. Cuando hace falta administrador, la misma app se relanza elevada solo para ese plan.

## Datos y privacidad
- Datos en `%LOCALAPPDATA%\Cellcom\PCOptimizer` (base de datos, historial, respaldos, cuarentena, logs). Las operaciones de equipo usan `%ProgramData%\Cellcom\PCOptimizer`.
- La única conexión a internet es la búsqueda de actualizaciones en GitHub, con consentimiento, y no envía información del equipo.
- Al desinstalar se pregunta si conservar los datos. Sin los respaldos, los cambios hechos ya no se pueden revertir.

## Actualizaciones
La app busca versiones nuevas en GitHub Releases según lo elegido en Configuración (Preguntar, Automático o Manual). Antes de instalar verifica el SHA-256 del paquete y, si la compilación tiene clave configurada, la **firma RSA del manifiesto** de Cellcom. No actualiza si hay un cambio o una reparación en curso.

## Versión portable
Descomprimí el ZIP portable en cualquier carpeta. Incluye `portable.flag`: si se le agrega la línea `data=app`, los datos se guardan en la subcarpeta `Datos` en lugar de `%LOCALAPPDATA%`.

## Para desarrolladores
- **Stack:** C# · .NET 10 LTS · WPF (MVVM con CommunityToolkit.Mvvm) · Generic Host · SQLite · Serilog · QuestPDF · xUnit.
- **Solución:** `CellcomPCOptimizer.slnx` con Core (lógica pura), Infrastructure (Windows), Persistence (SQLite), App (WPF) y Tests.
- **Compilar:** Visual Studio 2026 con «Desarrollo de escritorio de .NET».

| Documento | Contenido |
|---|---|
| [docs/GUIA_COMPILACION.md](docs/GUIA_COMPILACION.md) | Compilar, ejecutar y lista de verificación por fase. |
| [docs/GUIA_COMPILACION_PUBLICACION.md](docs/GUIA_COMPILACION_PUBLICACION.md) | Releases, instalador, portable y manifiesto firmado. |
| [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md) | Arquitectura, fuentes de datos y estado de cada fase. |
| [docs/METODOLOGIA_Y_LIMITACIONES.md](docs/METODOLOGIA_Y_LIMITACIONES.md) | De dónde sale cada dato, confiabilidad y lagunas. |
| [docs/MANUAL_USUARIO.md](docs/MANUAL_USUARIO.md) | Manual por página. |
| [docs/VERSIONES_SOPORTADAS.md](docs/VERSIONES_SOPORTADAS.md) | Versiones de Windows. |
| [docs/FIRMA_DE_CODIGO.md](docs/FIRMA_DE_CODIGO.md) | Estado de la firma digital y opciones. |
| [docs/RESULTADOS_PRUEBAS.md](docs/RESULTADOS_PRUEBAS.md) | Matriz de pruebas manuales. |
| [CHANGELOG.md](CHANGELOG.md) | Cambios por versión. |

**Publicar una versión:** subir `<Version>` en `Directory.Build.props`, anotar en `CHANGELOG.md`, y `git tag vX.Y.Z && git push origin vX.Y.Z`. GitHub Actions corre las pruebas y arma el release.

## Estado
Versión 0.8.1: las 8 fases del plan están implementadas y la app compila y funciona en Windows 10 22H2 (HP Pavilion dv5). La matriz de pruebas en otros equipos, Windows 11 y escalas de pantalla está pendiente ([docs/RESULTADOS_PRUEBAS.md](docs/RESULTADOS_PRUEBAS.md)).

## Licencias de terceros
- [QuestPDF](https://www.questpdf.com/) — licencia Community (gratuita para organizaciones con facturación anual menor a USD 1.000.000).
- El instalador se genera con [Inno Setup](https://jrsoftware.org/isinfo.php).
- Paquetes de Microsoft (.NET, Microsoft.Data.Sqlite, System.Management y otros) bajo licencia MIT.

---
© Cellcom Technology · Reconquista, Santa Fe, Argentina · [www.cellcomweb.com.ar](https://www.cellcomweb.com.ar)
