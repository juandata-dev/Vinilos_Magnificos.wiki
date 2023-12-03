# Prácitas para evitar el excesivo consumo de memoria

## Aplicación de Estructuras de Datos Eficientes

En la sección dedicada a las optimizaciones, se optó por implementar estructuras de caché utilizando HashMap. Esta elección permitió el almacenamiento eficiente de información detallada sobre álbumes, intérpretes y coleccionistas, tipos de datos que hemos estudiado en el curso y que se caracterizan por su eficiente uso de la memoria.

Para la gestión de imágenes en el desarrollo de la aplicación, se seleccionó la biblioteca _Glide_, esta biblioteca ofrece funcionalidades avanzadas para cachear tanto en memoria como en disco, simplificando considerablemente las tareas de caché y gozando de gran popularidad en la comunidad de desarrolladores.

![image](https://github.com/juandata-dev/Vinilos_Magnificos/assets/123519429/85264fda-c7a3-49a0-9f7d-e13d42317fdd)


Hemos evitado también la creación de objetos innecesarios, como aquellos declarados dentro de bucles. Utilizamos Retrofit para obtener datos del servicio 

![image](https://github.com/juandata-dev/Vinilos_Magnificos/assets/123519429/cec15a32-83a3-4388-b6fc-83ae7cbe6a6f)

Respecto al ciclo utilizado originalmente para obtener los álbumes de un coleccionista, inicialmente se implementó con un forEach. Sin embargo, se decidió migrar a ciclos indexados, que resultan menos costosos en términos de procesamiento en comparación con los iteradores o los ciclos de tipo forEach.
