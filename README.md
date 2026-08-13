# ElectronArt — descargas

Suite EDA para Windows: esquemático, simulación SPICE, diseño de PCB y visor 3D.
Desarrollada por **Electronik Lösungen**.

Acá se publican los instaladores. El producto, los planes, el manual y el
soporte están en **https://electroniklosungen.com.ar**

## Última versión

**[ElectronArt 9.0](../../releases/latest)** — Windows 10 y 11 de 64 bits.

| Archivo | Qué es |
|---|---|
| `ElectronArt-v9.0-win64-setup.exe` | **Instalador.** Doble clic y siguiente. No pide permisos de administrador, deja el acceso en el menú Inicio, trae desinstalador y asocia los archivos `.ea`. Actualizar no exige desinstalar. |
| `ElectronArt-v9.0-win64.zip` | **Portable.** Descomprimilo donde quieras; para sacarlo, borrás la carpeta. |

La primera vez, Windows puede mostrar un aviso de SmartScreen porque el archivo
es nuevo y todavía no tiene reputación: **Más información** ▸ **Ejecutar de
todas formas**.

## Verificar la descarga

Los SHA-256 de la 9.0:

| Archivo | SHA-256 |
|---|---|
| `ElectronArt-v9.0-win64-setup.exe` | `47db77f07863acf99a5fa33b297acb483c27a16c2535087b389b29cd313f166d` |
| `ElectronArt-v9.0-win64.zip` | `17316bb6cea5f6ebe0f8855c39ea1d3d18093ad064016104891eeab21b24dca5` |

En PowerShell:

```powershell
Get-FileHash ElectronArt-v9.0-win64-setup.exe -Algorithm SHA256
```

## Licencias

ElectronArt se activa con el correo de la compra, desde
**Preferencias ▸ Licencia** dentro del programa. La licencia se verifica sin
conexión: no hace falta estar en línea para trabajar.

---

© Electronik Lösungen — soporte@electroniklosungen.com.ar
