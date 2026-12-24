# menu-hunter

**menu-hunter v2.0** es un menú interactivo en Bash para explorar y gestionar las herramientas de Kali por categorías (`kali-tools-*`) en **Kali NetHunter sobre Termux / Android** (o cualquier Debian/Kali).

Muestra cada categoría con el conteo `(instaladas/total)` y, para cada paquete, su estado real: `[INSTALADO]`, `[NO INSTALADO]` o `[CONFIG]` (desinstalado pero con archivos de configuración).

![Vista previa de menu-hunter](assets/preview.png)

*Vista previa con datos de ejemplo de categorías de Kali. Izquierda: menú principal. Derecha: categoría information-gathering con los estados [INSTALADO], [NO INSTALADO] y [CONFIG].*

## Instalación

Un solo comando (descarga, instala en `/usr/local/bin` y lo ejecuta):

```bash
curl -fsSL https://raw.githubusercontent.com/CazadorRecon/menu-hunter/main/menu-hunter | sudo tee /usr/local/bin/menu-hunter >/dev/null && sudo chmod 755 /usr/local/bin/menu-hunter && menu-hunter
```

Alternativa con `git clone`:

```bash
git clone https://github.com/CazadorRecon/menu-hunter.git
cd menu-hunter
sudo install -m 755 menu-hunter /usr/local/bin/menu-hunter
menu-hunter
```

## Actualización

Para actualizar a la última versión, vuelve a ejecutar el mismo comando de instalación:

```bash
curl -fsSL https://raw.githubusercontent.com/CazadorRecon/menu-hunter/main/menu-hunter | sudo tee /usr/local/bin/menu-hunter >/dev/null && sudo chmod 755 /usr/local/bin/menu-hunter
```

## Uso

```bash
menu-hunter              # abre el menú
menu-hunter --version    # muestra la versión
menu-hunter --help       # ayuda
NO_COLOR=1 menu-hunter   # sin colores
```

### Opciones del menú principal

| Tecla | Acción |
|---|---|
| `1..N` | Abrir una categoría `kali-tools-*` |
| `S` | Buscar paquetes por nombre o descripción (hasta 40 resultados) |
| `U` | Actualización segura: `apt update` + `apt upgrade` |
| `G` | Actualización completa (`apt full-upgrade`), con aviso y confirmación |
| `I` | Instalar `kali-linux-default`, con aviso y confirmación |
| `L` | Listar paquetes instalados |
| `C` | Abrir CazadorRecon (solo aparece si está en `~/CazadorRecon-Termux` o `/home/kali/CazadorRecon-Termux`) |
| `0` | Salir |

Dentro de una categoría: `F` cambia el filtro (todas / instaladas / no instaladas), `N` / `P` pasan de página, `A` instala todas las herramientas que faltan de la categoría y `B` vuelve atrás.

Para cada herramienta: **1)** ver información, **2)** instalar (estándar o sin recomendados), **3)** ejecutar, **4)** desinstalar (`apt remove`, con `apt purge` opcional).

## Características

- Bucles `while true` en lugar de recursión, para sesiones largas sin acumular llamadas.
- Estado de instalación en caché con una sola consulta a `dpkg-query` (rápido en el celular); distingue `config-files`.
- Las categorías leen `Depends`, `PreDepends` y `Recommends` (incluidas alternativas `|`), omitiendo paquetes virtuales y duplicados.
- Búsqueda de paquetes (`S`).
- `U` hace una actualización segura; `G` (`full-upgrade`) e `I` (`kali-linux-default`) muestran el espacio en disco, advierten y piden confirmación `[s/N]`.
- **Ejecutar** detecta los binarios reales del paquete con `dpkg -L` y, si hay varios, muestra un selector; ofrece `--help`, argumentos o ejecución directa con confirmación.
- Desinstalación con `apt remove` y `purge` opcional.
- Instalación con `--no-install-recommends` para ocupar menos espacio.
- Filtro `F`, instalación de toda una categoría `A` y paginación `N` / `P`.
- Atajo opcional `C` a CazadorRecon.
- Banner adaptable al ancho de la pantalla (30–64 columnas) y respeto de `NO_COLOR` / terminales sin TTY.
- Funciona como `root` o con `sudo` (`as_root`), valida las entradas y sale limpiamente con Ctrl-D.

## Requisitos

- Bash 4+ (`#!/usr/bin/env bash`)
- `apt`, `apt-cache`, `dpkg` y `dpkg-query`
- `sudo` si no se ejecuta como `root`

## Seguridad

`menu-hunter` instala, actualiza y elimina paquetes del sistema con `apt`. Revisa las confirmaciones antes de aceptar, especialmente en `G` e `I`.
