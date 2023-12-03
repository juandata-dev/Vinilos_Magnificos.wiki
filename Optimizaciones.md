# Optimización del Código y Gestión de Caché en el Sprint 3

En este sprint 3, hemos enfocado nuestras optimizaciones en el código para integrar una eficiente gestión de caché utilizando _HashMap_. Esto se aplica especialmente al almacenar información de los coleccionistas cuando se accede a sus detalles. Los cambios implementados se detallan a continuación:

### Gestor de Caché

Hemos implementado estructuras de caché utilizando _HashMap_, destinadas al almacenamiento en memoria de datos sobre _performers_, _álbumes _y _coleccionistas_.

Decidimos almacenar datos específicamente al ingresar en el detalle de cada elemento. La razón detrás de esto es que la información detallada tiende a permanecer constante, a diferencia de los listados totales, que pueden incluir nuevos _álbumes_, _performers _ o _coleccionistas _añadidos por otros usuarios. Para mantener actualizados estos listados, se realizan peticiones de red.

Cuando la información no se encuentra en el caché, se efectúa la correspondiente solicitud al servicio, guardando los datos en el _HashMap _para su uso futuro. Esto previene la necesidad de solicitar repetidamente la misma información al servicio, agilizando así el procesamiento de datos.

![image](https://github.com/juandata-dev/Vinilos_Magnificos/assets/123519429/4db02e43-3309-4def-8a12-97d69187e705)

Con las optimizaciones implementadas, la aplicación se ha vuelto más robusta y rápida en el acceso a datos gracias al uso de caché y otras microoptimizaciones, así como prácticas de consumo eficiente de memoria.

