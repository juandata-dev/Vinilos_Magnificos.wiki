# Micro - Optimizaciones

Evaluación con Lint en el Sprint 3.

En este sprint 3, al igual que en el sprint 2, se llevó a cabo el análisis estático del código mediante el uso de Lint, herramienta de Android. Los resultados obtenidos en esta inspección se describen a continuación:
Se identificaron 2 advertencias en la categoría de Rendimiento, agrupadas en un solo conjunto:

### Recursos No Utilizados
Lint señaló la presencia de referencias inutilizadas en los archivos _colores.xml_ y _strings.xml_. Se procedió a eliminar estos elementos no empleados.

![image](https://github.com/juandata-dev/Vinilos_Magnificos/assets/123519429/a5e20e61-81e5-4aee-8520-0d52bacf3149)

Además, se detectó una advertencia en la categoría de Accesibilidad. Esta se corrigió eliminando la propiedad focusable en el XML del layout _fragment_album_create_.

Tras identificar estos puntos, se efectuó un proceso de refactorización para mejorar estos aspectos, centrado en la eliminación de recursos no utilizados. Posteriormente, se realizó una nueva evaluación con Lint, cuyos resultados fueron los siguientes:

Se observó que ya no existían hallazgos en la categoría de Rendimiento de la aplicación, es decir, se eliminaron todos los errores y advertencias previamente identificados.

Es importante destacar que, desde el inicio del desarrollo de la aplicación, se tuvieron en cuenta las buenas prácticas de programación. Esto fue crucial, ya que también se realizó una revisión minuciosa del código en busca de microoptimizaciones. Se constató que no había referencias indebidas a variables u objetos dentro de bucles, ni llamadas innecesarias en los ciclos de vida de los componentes de la aplicación.

[Viedo de Micro optimización](https://www.loom.com/share/a1c81823579749519485a6bdd3d3e5d9?sid=ebdb76ce-109f-407f-a9a0-ec8b06eea356)