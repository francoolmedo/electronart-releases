# ElectronArt — descargas

**Suite EDA de escritorio para Windows**: esquemático, simulación SPICE, diseño
de PCB con DRC y Gerber, visor 3D y editor Ladder/PLC — en el mismo programa y
**sin conexión**. Desarrollada por **Electronik Lösungen**.

El producto, los planes, el manual y el soporte están en
**https://electroniklosungen.com.ar** · Acá se publican los instaladores.

## Última versión

**[ElectronArt 9.2](../../releases/latest)** — Windows 10 y 11 de 64 bits.

Trae el **asistente de diseño**: le pedís lo que necesitás en castellano y te
muestra el cambio dibujado sobre tu diseño **antes** de hacerlo —en oro lo que
agrega, tachado lo que saca, con su recorrido lo que mueve— y no toca nada
hasta que aceptás. Puede correr **en tu máquina**, contra un modelo local: ahí
el diseño no sale de tu computadora.

| Archivo | Qué es |
|---|---|
| `ElectronArt-v9.2-win64-setup.exe` | **Instalador.** Doble clic y siguiente. No pide permisos de administrador, deja el acceso en el menú Inicio, trae desinstalador y asocia los archivos `.ea`. Actualizar no exige desinstalar. |
| `ElectronArt-v9.2-win64.zip` | **Portable.** Descomprimilo donde quieras; para sacarlo, borrás la carpeta. |

La primera vez, Windows puede mostrar un aviso de SmartScreen porque el archivo
es nuevo y todavía no tiene reputación: **Más información** ▸ **Ejecutar de
todas formas**.

## Verificar la descarga

Los SHA-256 de la 9.2:

| Archivo | SHA-256 |
|---|---|
| `ElectronArt-v9.2-win64-setup.exe` | `61481ac572f26e0314fbb748faddf446f20e93ff624654e8525d9b9be57ed948` |
| `ElectronArt-v9.2-win64.zip` | `2f485197b4c2077cd5b62787937c609d3eefffa57c2bf828ba944c2c4bd63adb` |

En PowerShell:

```powershell
Get-FileHash .\ElectronArt-v9.2-win64-setup.exe -Algorithm SHA256
```

Si el número que sale coincide con el de arriba, el archivo llegó entero.

## Qué hace

- **Esquemático** con símbolos ANSI e IEC, y biblioteca de componentes reales.
- **Simulación SPICE** integrada: transitorio, barrido, Monte Carlo y FFT.
- **PCB** multicapa con reglas, planos de cobre, pares diferenciales y
  autorouter. Salida **Gerber, Excellon, IPC-2581, ODB++** y **STEP 3D**.
- **Visor 3D** con los modelos reales de cada componente, no primitivas.
- **Ladder / PLC** y esquemas eléctricos **IEC 60617**, con simulación del
  esquema de mando. Es lo que no trae ninguna de las otras suites.
- **Importa KiCad, EAGLE, Gerber, IPC-2581 y ODB++**: tus proyectos abren acá.

## Precio

La **edición gratuita no vence y no pide tarjeta**. Las pagas son anuales, con
licencia offline: el programa no necesita conectarse para funcionar.

Comparación honesta con KiCad, Altium, EasyEDA, Flux y Proteus —incluidos los
casos en los que te conviene otro y no éste— en
**https://electroniklosungen.com.ar/comparacion.html**

## Sistema

Windows 10 u 11 de 64 bits. No hace falta tener Python instalado.

---

*Este repositorio sólo aloja los binarios publicados: pesan más de lo que
admite el hosting del sitio. El código no es abierto.*
