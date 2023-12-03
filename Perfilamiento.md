# Perfilamiento

### Perfilamiento de la Aplicación Vinilos en el Sprint 3

En este sprint, realizamos un perfilamiento de nuestra aplicación Vinilos y comparamos los resultados con evaluaciones anteriores. Se utilizaron un dispositivo movil, obteniendo los siguientes hallazgos:

### CPU y Memoria en el Inicio
Se notó un uso significativo de la CPU y de la memoria RAM durante el arranque de la aplicación, con picos que no exceden el 50% para la CPU y 220Mb para la RAM. El uso de la red para las solicitudes al servicio y el consumo energético se mantuvieron en niveles bajos.

### CPU
En este dispositivo, los picos más altos de la CPU alcanzaron casi el 50%, atribuidos principalmente a la app y a los procesos del sistema operativo. Se registraron 32 threads.

### Memoria RAM
La utilización de la memoria RAM se mantuvo alrededor de los 96Mb, observando un mayor consumo al iniciar la actividad.

### Red
El uso de la red mostró picos durante las interacciones del usuario, especialmente al cargar álbumes, artistas y coleccionistas, donde se efectuaban llamadas al servicio. En el detalle, se realizó una única consulta, almacenando la información en caché para accesos futuros.

### Energía
El consumo energético mostró algunos picos que excedieron los niveles 'ligeros', pero se mantuvieron en niveles medios.

### Profiler General
El procesamiento de la CPU presentó picos que no superaron el 4%, gracias a mejores recursos del dispositivo (4 núcleos). La memoria RAM se mantuvo estable, el uso de la red fue menor y el consumo de energía bastante bajo.

### Conclusiones
El dispositivo Xiaomi 10T Pro mostró mayor procesamiento de la CPU y consumo energético. El dispositivo reporto un aumento leve en el uso de la memoria RAM al iniciar la aplicación, posiblemente debido a la estructura de caché para almacenar datos de álbumes, intérpretes y coleccionistas. Se redujeron las solicitudes de red gracias al caché, lo que agilizó la consulta de información. En cuanto al consumo energético, el único dispositivo que superó los niveles 'ligeros' fue el primero, posiblemente debido a su versión de Android y a sus limitados recursos.
