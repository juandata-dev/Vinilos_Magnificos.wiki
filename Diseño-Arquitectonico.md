# Documento de Diseño Arquitectónico - Aplicación de Álbumes de Vinilo

## Visión General
Este documento describe la arquitectura detallada de la aplicación "Álbumes de Vinilo" que utiliza el patrón arquitectónico MVVM (Model-View-ViewModel) en el desarrollo de aplicaciones móviles para Android. Proporciona una descripción de los componentes, tecnologías y patrones arquitectónicos utilizados en la aplicación.

## Objetivos
Los objetivos clave del diseño arquitectónico son:
- Definir la estructura general de la aplicación.
- Especificar los componentes clave y su interacción.
- Identificar las tecnologías y patrones arquitectónicos utilizados.
- Proporcionar una base para el desarrollo, pruebas y despliegue.

## Arquitectura MVVM
La arquitectura de la aplicación "Álbumes de Vinilo" sigue el patrón de arquitectura MVVM, que se compone de tres capas principales:

1. **Model (Modelo):** Representa la lógica empresarial y los datos de la aplicación. Incluye clases que gestionan los álbumes, pistas y la comunicación con el backend.
2. **View (Vista):** Interfaz de usuario (UI) que incluye las actividades y fragmentos para mostrar la lista de álbumes y los detalles de un álbum seleccionado.
3. **ViewModel:** Capa intermedia entre el Modelo y la Vista. Contiene la lógica de presentación y expone datos a la Vista a través de objetos LiveData y métodos.

![Arquitectura MVVM para Android](https://github.com/alvaro-salazar/ViniloTunes/assets/43754402/647b36bb-723a-4859-9c5f-72a236c1456a)

## Componentes Clave
Los componentes clave de la aplicación son los siguientes:

### Backend
- **Lenguaje de Programación:** Java/Kotlin.
- **Servidor:** Se encuentra en la URL [[URL_DEL_BACKEND](http://miso.denkitronik.com:3000)http://miso.denkitronik.com:3000/].
- **APIs:** Utiliza servicios web RESTful para obtener información sobre álbumes y detalles específicos.

### Frontend (Android)
- **Lenguaje de Programación:** Kotlin.
- **Android SDK:** Utiliza las bibliotecas y APIs de Android para desarrollar la aplicación móvil.
- **Interfaz de Usuario (UI):** Define las pantallas, actividades y fragmentos para mostrar la lista de álbumes y detalles de álbum.
- **ViewModels:** Implementa ViewModels que interactúan con el Modelo y proporcionan datos observables a la Vista.

## Comunicación
La comunicación entre el frontend y el backend se realiza a través de solicitudes HTTP/HTTPS utilizando el protocolo RESTful. Las respuestas se manejan en formato JSON para intercambiar datos.

## Seguridad
Se implementarán medidas de seguridad, como el uso de HTTPS y la autenticación en el servidor, para proteger los datos y garantizar la privacidad de los usuarios.

## Bibliotecas y Tecnologías
La aplicación utiliza las siguientes bibliotecas y tecnologías clave:
- **Retrofit:** Biblioteca de cliente HTTP para realizar solicitudes RESTful al backend.
- **LiveData:** Componente de arquitectura de Android para observar y actualizar datos en tiempo real.
- **ViewModel:** Parte de la arquitectura de componentes de Android para la gestión de la presentación y datos.

## Escalabilidad
La arquitectura MVVM se diseña para ser escalable, permitiendo la adición de más funcionalidades y características según sea necesario en futuras versiones de la aplicación. Además, la separación de responsabilidades facilita la incorporación de nuevas pantallas y características.

## Pruebas
Se realizarán pruebas unitarias y de integración para garantizar la calidad y fiabilidad de la aplicación. Esto incluye pruebas de ViewModel y pruebas de comunicación con el backend.

## Conclusiones
Este documento proporciona una visión general de la arquitectura MVVM utilizada en la aplicación "Álbumes de Vinilo". Servirá como guía para el desarrollo, facilitando la colaboración entre los miembros del equipo y el seguimiento del diseño arquitectónico.

## Referencias
- [Documentación de Retrofit](https://square.github.io/retrofit/)
- [Documentación de LiveData](https://developer.android.com/topic/libraries/architecture/livedata)
- [Documentación de ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel)