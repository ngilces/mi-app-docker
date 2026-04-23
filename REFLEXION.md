**TRANSFERENCIA**

**Opción A — Múltiples tags en un solo pipeline:**  
Crea una segunda versión de tu app (cambia el contenido de `index.html`), haz commit, y publica como `v1.1.0`. Verifica en Packages que ahora tienes ambas versiones disponibles (`1.0.0` y `1.1.0`) y que `latest` apunta a la nueva. 
¿Cuándo sería peligroso usar siempre `latest` en producción?

Al crear una segunda versión de la aplicación y publicarla como v1.1.0, noté cómo GitHub Container Registry mantiene múltiples versiones de una misma imagen (1.0.0 y 1.1.0) y actualiza automáticamente la etiqueta latest para apuntar a la más reciente.
Considerando esto la peligrosidad del uso de la etiqueta latest en producción radica en que no garantiza estabilidad ni control sobre los cambios. 
Pues cada vez que se publica una nueva versión, latest se actualiza automáticamente, lo que significa que un sistema en producción podría cambiar su comportamiento sin previo aviso, incluso introduciendo errores o incompatibilidades. Rompiendo uno de los principios clave en DevOps, que es la reproducibilidad de los entornos, ya que no se puede asegurar que hoy y mañana se esté ejecutando exactamente la misma versión del sistema.


**REFLEXIÓN ESCRITA**

1. ¿Qué ventaja tiene disparar el pipeline con un tag en lugar de con cada push? ¿Cómo cambia el flujo de trabajo del equipo?

Disparar el pipeline con un tag en lugar de con cada push tiene la ventaja de que introduce control y intención en el proceso de despliegue. Siendo así que no cada cambio en el código implica una versión lista para producción, por lo que usar tags permite que el equipo decida explícitamente cuándo una versión está lo suficientemente estable para ser publicada. 
Esto cambia el flujo de trabajo al separar el desarrollo continuo como lo son los commits y pushes frecuentes del proceso de release, haciendo que los despliegues sean eventos controlados y alineados con versiones específicas del software, en lugar de ser automáticos e inestables.


2. ¿Cuál es la diferencia entre usar `latest` y una versión específica como `1.0.0` al desplegar en producción?

Su diferencia está en producción principalmente por la estabilidad y la reproducibilidad. La etiqueta latest siempre apunta a la versión más reciente, lo que puede provocar cambios inesperados si se publica una nueva imagen, incluso con errores. 
En cambio, una versión específica es inmutable y garantiza que el sistema siempre ejecutará exactamente el mismo código, permitiendo reproducir comportamientos y facilité el debugging y evitando fallos inesperados en producción.



3. El proyecto anterior ya tenía 6 tags creados. ¿Qué significaría haber tenido este workflow desde el principio?

Considerando ese caso cada uno de esos tags habría generado automáticamente una imagen Docker versionada en GitHub Container Registry. Aunque esto significaría que habría un historial completo de versiones desplegables, listas para ser utilizadas o revertidas en cualquier momento, sin necesidad de reconstruir manualmente las imágenes.