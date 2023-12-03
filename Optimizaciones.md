# Optimización del Código y Gestión de Caché en el Sprint 3

En este sprint 3, hemos enfocado nuestras optimizaciones en el código para integrar una eficiente gestión de caché utilizando _HashMap_. Esto se aplica especialmente al almacenar información de los coleccionistas cuando se accede a sus detalles. Los cambios implementados se detallan a continuación:

### Gestor de Caché

Hemos implementado estructuras de caché utilizando _HashMap_, destinadas al almacenamiento en memoria de datos sobre _performers_, _álbumes _y _coleccionistas_.

Decidimos almacenar datos específicamente al ingresar en el detalle de cada elemento. La razón detrás de esto es que la información detallada tiende a permanecer constante, a diferencia de los listados totales, que pueden incluir nuevos _álbumes_, _performers _ o _coleccionistas _añadidos por otros usuarios. Para mantener actualizados estos listados, se realizan peticiones de red.

Cuando la información no se encuentra en el caché, se efectúa la correspondiente solicitud al servicio, guardando los datos en el _HashMap _para su uso futuro. Esto previene la necesidad de solicitar repetidamente la misma información al servicio, agilizando así el procesamiento de datos.

No Utilización de SharedPreferences

Contrario a lo inicialmente implementado, decidimos no emplear _SharedPreferences _ para almacenar información del collector. Este tipo de almacenamiento en disco se utiliza más adecuadamente para datos primitivos como (_enteros_, _booleanos_, _cadenas de texto_). Por ejemplo, para guardar un booleano que indica si un usuario está logueado, un ID de usuario o un token. Dada la complejidad de almacenar objetos en _SharedPreferences_, esta opción se descartó.

Inicialmente, se serializó la clase Collector, pero al agregar propiedades como álbum, surgió la necesidad de serializar otras clases con la anotación @Serializable. No obstante, surgieron problemas con la serialización de datos de tipo Date. Se exploraron alternativas para importar estos datos desde otras bibliotecas, pero sin éxito.

Con las optimizaciones implementadas, la aplicación se ha vuelto más robusta y rápida en el acceso a datos gracias al uso de caché y otras microoptimizaciones, así como prácticas de consumo eficiente de memoria.

