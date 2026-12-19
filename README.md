![Zeasy · Ciberseguridad, redes y PowerShell · Foca ASCII animada](./zeasy.svg)

**Hola, soy Zeasy.** ¿Qué ocurre en mi equipo cuando abro una página web? Esa es una de las preguntas con las que aprendo a programar. Me gusta seguir el recorrido de una conexión y escribir pequeños scripts para entender lo que veo.

## Proyecto destacado · [Ipgeo](https://github.com/zEaSy021/Ipgeo)

¿A qué servidores se conecta un dispositivo? **Ipgeo** analiza capturas de Wireshark con PowerShell y TShark para identificar consultas DNS, nombres de servidor e IP de destino y estimar su ubicación.

[![Mapa ASCII animado de Ipgeo con conexiones simuladas entre seis IP de ejemplo](https://raw.githubusercontent.com/zEaSy021/Ipgeo/main/ipgeo.svg)](https://github.com/zEaSy021/Ipgeo)

[Ver el código y la guía de uso →](https://github.com/zEaSy021/Ipgeo#readme)

## Proyecto destacado · [Ink Rush 3D](https://github.com/zEaSy021/InkRush3D)

¿Hasta dónde puedes llegar sin chocar? En **Ink Rush 3D**, un juego de carreras infinitas hecho con Godot y GDScript, acompañas a Nova Noir por tres mundos. Esquiva obstáculos, atraviesa portales y recoge monedas para personalizar su ropa y mejorar los potenciadores.

[![Nova Noir corre por Distrito 07 en una animación ASCII](https://raw.githubusercontent.com/zEaSy021/InkRush3D/main/docs/ink-rush.gif)](https://github.com/zEaSy021/InkRush3D)

[Ver el código y cómo jugar →](https://github.com/zEaSy021/InkRush3D#readme) · [Créditos del modelo de Vault Models y licencia CC BY 4.0](https://github.com/zEaSy021/InkRush3D/blob/main/CREDITS.md)

## Una prueba en PowerShell

Para ver qué aplicaciones mantienen conexiones TCP abiertas en Windows, puedes ejecutar esta consulta de solo lectura.

```powershell
Get-NetTCPConnection -State Established |
    Group-Object OwningProcess |
    Sort-Object Count -Descending |
    Select-Object -First 5 Count, @{Name='PID'; Expression={$_.Name}}
```

Cada fila muestra un proceso. **Count** indica cuántas conexiones tiene abiertas y **PID** permite localizarlo en la pestaña *Detalles* del Administrador de tareas.

> 🧪 **Prueba a comparar** los resultados antes y después de abrir el navegador. Una sola pestaña puede generar varias conexiones y el número cambia mientras la página carga.
