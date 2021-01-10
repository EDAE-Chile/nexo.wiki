El subsistema de control y telemetría se encarga de las siguientes tareas (en orden de prioridad):

1. Llevar a cabo la rutina de lanzamiento, incluyendo ignición inicial, separación de _payload_ y _booster_ y despliegue de paracaídas, entre otros.
2. Transmisión de coordenadas GPS mediante 3G para facilitar el proceso de recuperación.
3. Almacenamiento de telemetria de antes, durante y luego del despegue del cohete.
4. Transmisión en vivo de telemetria a base terrestre para despliegue de información.
5. Transmisión de señal de video desde cohete a la base terrestre.

La arquitectura actual está conformada por los siguientes sistemas y subsistemas:
* Base terrestre
  * Sistema de ignición
  * Sistema de recepción de telemetría
  * Interfaz de telemetría y video
* Control a bordo
  * Sistema de separación (actuadores)
  * Sistema de recopilación y transmisión de telemetria
  * Sistema de geolocalización
  * Sistemas de redundancia de control

Para mayor información sobre este subsistema, referirse a la [wiki](https://github.com/EDAE-Chile/control/wiki) de su repositorio.