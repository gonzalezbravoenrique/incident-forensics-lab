# Análisis forense en Linux · Recogida en vivo

El 8 de mayo de 2026 se registró el estado de la máquina `labvm`. El informe conserva las interfaces, las rutas, los procesos y los sockets que podían observarse durante la recogida. La práctica incluye la sesión de terminal que explica el método y un ejercicio de lectura de registros.

<picture>
  <source media="(max-width: 640px)" srcset="docs/img/ventana-de-recogida-movil.svg">
  <img src="docs/img/ventana-de-recogida.svg" alt="El informe de labvm del 8 de mayo de 2026 empieza a las 11:01:22 UTC y termina a las 11:06:25 UTC. Entre las marcas transcurren 5 minutos y 3 segundos." width="880">
</picture>

[Abrir el informe de la máquina](report-file.md) · [Seguir la sesión de terminal](terminal.md) · [Examinar los registros](logs.md)

## Qué contiene el informe

| Evidencia | Comando de la práctica | Pregunta que ayuda a responder |
|---|---|---|
| Fecha y sistema | `date` y `uname -a` | ¿Qué máquina se observó y en qué intervalo? El informe identifica `labvm`, Linux `5.15.0-60-generic` y arquitectura `aarch64`. |
| Interfaces y rutas | `ifconfig -a` y `route -n` | ¿Qué interfaces y rutas conocía el sistema durante la recogida? |
| Procesos | `ps axu` | ¿Qué procesos aparecían en el momento de la consulta y con qué usuario? |
| Sockets | `netstat -ano` | ¿Qué sockets y estados de conexión quedaron registrados? |

Las marcas `11:01:22` y `11:06:25 UTC` delimitan la recogida. El momento de un posible acceso indebido tendría que establecerse con los registros de actividad. [Ver las marcas originales](report-file.md)

## Cómo leer el historial de accesos

| Fuente | Qué aporta en este laboratorio | Cómo consultarla |
|---|---|---|
| `/var/log/auth.log` | Mensajes de autenticación y autorización que los servicios hayan enviado a ese registro. | `less /var/log/auth.log` |
| `/var/log/btmp` | Intentos de inicio de sesión fallidos que quedaron registrados. | `lastb -f /var/log/btmp` |
| `/var/log/wtmp` | Historial de inicios y cierres de sesión, además de eventos como arranques. | `last -f /var/log/wtmp` |

Para las sesiones abiertas en el momento de la consulta se usa `who`. Un fallo de autenticación aporta una pista. Para sostener una intrusión, habría que relacionarlo con la cuenta, el origen, la hora y la actividad posterior. [Ejemplos de registros de la práctica](logs.md) · [Manual de last y lastb](https://manpages.debian.org/unstable/util-linux/last.1.en.html)

El sistema sigue cambiando mientras se ejecutan los comandos. El informe es una captura textual de estado y el repositorio documenta su lectura. Un volcado de memoria o una imagen de disco aportarían evidencias diferentes.
