# Prácticas Para Evitar ANRs

### Implementación de Corrutinas

Un enfoque recomendado para prevenir los ANRs (Application Not Responding) en nuestra aplicación es asignar las tareas de solicitudes de red a operaciones asíncronas. Esto se logra mediante el uso de corrutinas en Kotlin, las cuales se empezaron a aplicar desde el Sprint anterior. 

En el **Sprint 3**, continuamos con su uso para desarrollar las historias de usuario **HU006**, **HU007** y **HU008**, como se explica a continuación:

Se observa que en la interfaz se emplean funciones de suspensión (_suspend fun_) que definen los métodos GET utilizados por Retrofit para enviar solicitudes al servicio.

![image](https://github.com/juandata-dev/Vinilos_Magnificos/assets/123519429/7ed9c915-9d20-4d11-9632-ee85bd00176a)

Por último, desde el _CollectorViewModel_, se gestiona el llamado a estos métodos para recabar información del coleccionista y sus álbumes mediante el _ViewModelScope_. Aquí se utiliza el Dispatcher IO, adecuado para realizar solicitudes de red y procesos de lectura/escritura. De esta forma, aseguramos que estas operaciones no se ejecuten en el hilo principal (_MainThread_), previniendo así el bloqueo de nuestra interfaz gráfica y la aparición de un ANR.