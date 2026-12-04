# BrainHub

![BrainHub](media/brainhub_portada.png)

**El cerebro a bordo que convierte un robot cuadrúpedo en una plataforma autónoma, abierta y lista para que cualquiera la programe.**

BrainHub es la plataforma desarrollada en la Universidad Politécnica de Cartagena que conecta el robot cuadrúpedo Unitree Go2 de la **Sala Reto-Robotics-Hub** con los equipos de estudiantes de Reto-UPCT. Reúne el software que se comunica con el robot, gestiona su navegación y da acceso a los equipos, de modo que cada nuevo reto pueda arrancar sin rehacer la solución desde cero.

🌐 **Web oficial de la sala:** [reto-upct.github.io/reto-robotics-hub](https://reto-upct.github.io/reto-robotics-hub/)

---

## La idea

Un robot cuadrúpedo comercial sale de la caja como una máquina cerrada: camina, se equilibra y obedece a un mando. Nada más.

BrainHub nace para romper esa barrera. Que un robot de última generación deje de ser un objeto de exposición y se convierta en una **plataforma de aprendizaje, investigación y divulgación**. Que cualquier alumno o equipo pueda enviarle una misión, ver lo que ve y verlo moverse por sí solo, **sin tocar el robot, sin sus credenciales y sin conocer sus entrañas**.

<p align="center">
  <img src="media/brainhub_frontal.jpg" width="48%" alt="BrainHub montado sobre el Go2" />
  <img src="media/brainhub_superior.jpg" width="48%" alt="Carcasa de BrainHub vista desde arriba" />
</p>

## Qué hemos construido

Diseñado y desarrollado desde cero, de la electrónica a la última línea de software.

**Hardware a bordo.** Va montado sobre el Go2 en dos partes: una base fija y un módulo extraíble con carcasa impresa en 3D, que aloja el ordenador embarcado, la red inalámbrica propia y la alimentación, e incorpora raíles laterales para que los equipos fijen sus propios módulos.

**Tres piezas de software:**

| Pieza | Qué hace |
|---|---|
| **Núcleo de comunicación y servicios** | Mantiene la conexión con el robot y centraliza telemetría, cámara, LiDAR, mapas y órdenes de control. |
| **Motor de navegación propio** | Planifica y ejecuta los desplazamientos, sigue los recorridos y gestiona obstáculos, paradas y cancelaciones. |
| **Pasarela de acceso para equipos** | Comprueba identidad y permisos de cada equipo, gestiona el turno de control y registra toda la actividad. |

Esta separación permite que los equipos desarrollen sus retos sin modificar la navegación interna ni usar las credenciales del robot.

## Navegación autónoma

El robot no se limita a seguir una trayectoria: interpreta el entorno mientras avanza y modifica el recorrido para llegar a su destino.

- **Replanificación en marcha.** Al acercarse a un obstáculo recalcula la trayectoria sin detenerse.
- **Obstáculos y personas.** Evita obstáculos fijos y en movimiento, incluidas personas que se cruzan en su camino, y anticipa el conflicto cuando tiene espacio.
- **Pasos estrechos y bloqueos.** Ajusta orientación y velocidad antes de entrar en un paso estrecho; si el camino está bloqueado busca una alternativa, y si no hay salida se detiene y vuelve a evaluar.
- **Marcha natural.** Prioriza avanzar de frente, sin desplazamientos laterales ni de espaldas innecesarios, con maniobras cortas de recuperación cuando hacen falta.

| En la sala | |
|---|---|
| **≈ 3 m** | distancia a la que detecta un bloqueo y empieza a buscar alternativa |
| **≈ 18 cm** | margen a cada lado del cuerpo con el que cruzó un paso estrecho entre taburetes sin tocar nada |
| **≈ 100.000** | ejecuciones en el banco de simulación (pasillos, obstáculos bajos, personas que cruzan, pasos estrechos, arranques bloqueados) |
| **200+** | programas de prueba hasta llegar a la versión actual |

### En acción

▶️ **[Navegación autónoma en la sala](media/brainhub_navegacion_autonoma.mp4)**: el robot traza su ruta, rodea los obstáculos y llega a su destino por sí mismo.

▶️ **[BrainHub y el Go2 (vídeo de la web oficial)](https://reto-upct.github.io/reto-robotics-hub/video/go2-brain.mp4)**

<p align="center">
  <img src="media/brainhub_lateral.jpg" width="48%" alt="BrainHub en movimiento" />
  <img src="media/brainhub_trasera.jpg" width="48%" alt="BrainHub visto desde atrás" />
</p>

## Cómo trabajan los equipos con el robot

**Web de control (`http://brainhub.local`).** Se ejecuta en el propio BrainHub y reúne en una sola interfaz todo lo necesario para operar el robot sin programar: mapa y posición, cámara en directo, fotos y vídeo, LiDAR y sensores, estado del sistema, destinos sobre el mapa, puntos con nombre, recorridos de varios puntos, vuelta al origen y parada en cualquier momento.

**SDK de Python y API documentada con OpenAPI.** Las mismas capacidades desde código, para integrarlas en programas propios y combinarlas con la lógica y los sensores de cada reto. Python 3.8 o superior, sin librerías adicionales, o cualquier otro lenguaje a través de la API.

Lo que puede hacer un equipo:

- Consultar el estado del robot: posición, velocidad, batería y modo.
- Usar la cámara: imagen en directo, fotos y secuencias.
- Recibir datos del LiDAR y eventos en directo (inicio y fin de misión, obstáculos, avisos).
- Mover el robot: ir a un punto, girar, recorrer rutas de hasta 20 puntos y volver al inicio.
- Comprobar si un punto es alcanzable sin mover el robot.

**Seguridad por diseño:**

- Cada equipo tiene su propio token, con su rol y sus permisos. Sin token no se mueve el robot.
- Solo un equipo controla el robot a la vez. Si su programa deja de responder, el turno caduca y el robot se detiene.
- Parar y cancelar están siempre disponibles para cualquiera.
- Límites de velocidad, de zona del mapa y de puntos por ruta para cada equipo.
- Todas las órdenes quedan registradas.
- Los módulos de los equipos se validan primero en simulación y solo después en el robot real, bajo supervisión.

> El SDK, la especificación OpenAPI, la guía para equipos y los ejemplos se descargan desde la web local de la sala. El núcleo, el motor de navegación y la integración con el robot se mantienen en privado.

## Demostraciones públicas

- **Jornada inaugural de SMART Industry 5.0 Dual** (CEEIC, Cartagena, octubre de 2026): demostración ante empresas, instituciones y emprendedores.
- **Semana de la Ciencia y la Tecnología de la Región de Murcia** (octubre de 2026): taller "Perro robótico" de la UPCT.
- **Bienvenida a los nuevos alumnos** de la UPCT en la Casa del Estudiante y visitas institucionales a la universidad.

## En los medios

- [UPCT · Una decena de estudiantes de la UPCT participa en el programa Smart I5.0 Dual del CEEIC](https://teleco.upct.es/news/una-decena-de-estudiantes-de-la-upct-participa-en-el-programa-de-emprendimiento-en-industria-5-0-del-ceeic)
- [Murciadiario · SMART Industry 5.0 Dual arranca con una demostración de robótica avanzada de la UPCT](https://www.murciadiario.com/actualidad-economica/empresas/smart-industry-50-dual-herjimar-arranca-record-participacion-doce-retos-industriales/20261009124411149928.html)
- [Cartagena Actualidad · Talleres de la UPCT en la Semana de la Ciencia y la Tecnología](https://www.cartagenaactualidad.com/articulo/universidad-e-innovacion/mas-medio-centenar-talleres-muestran-secyt-como-resuelve-retos-reales-upct/20261022111223229368.html)
- [UPCT · Un perro robótico recibe a los nuevos alumnos en la Casa del Estudiante](https://servicioestudiantes.upct.es/news/un-perro-robotico-recibe-a-los-nuevos-alumnos-en-la-casa-del-estudiante-durante-su-recorrido-por-toda-la-upct)

## Hacia dónde vamos

Misiones cada vez más largas y autónomas, interacción por voz y visión, la llegada de robots humanoides a la sala y un robot capaz de ayudar a quien se cruce en su camino por la universidad y luego retomar su tarea.

---

Proyecto desarrollado por **Jaime Sánchez Ardil**, responsable de la Sala Reto-Robotics-Hub junto a Lucía López Martínez, dentro de la *Beca de formación en Robótica Humanoide* de la Universidad Politécnica de Cartagena. Actividad de la sala patrocinada por la Fundación Séneca – Agencia de Ciencia y Tecnología de la Región de Murcia (Programa Regional de Cultura Científica e Innovadora 2026).
