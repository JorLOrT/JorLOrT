# Jorge · Desarrollo de software

**Aplicaciones web, APIs y automatización de procesos**  
Arequipa, Perú

Desarrollo software para operaciones cotidianas, desde controlar existencias hasta seguir una entrega en tiempo real. Trabajo en la interfaz, el backend y el despliegue, con atención a cómo se registran, consultan y comparten los datos.

## Proyectos públicos

- **[Rappi2](https://github.com/JorLOrT/rappi2) · Logística y entregas**  
  Plataforma con cotización de envíos, seguimiento GPS en vivo y una PWA para conductores. `React` · `FastAPI` · `PostgreSQL` · `Redis`
- **[AlmacenDB](https://github.com/JorLOrT/AlmacenDB) · Gestión de inventarios**  
  Sistema para gestionar almacenes, validar stock y registrar compras y ventas. `React` · `Express` · `MongoDB` · `Docker`
- **[Biblioteca](https://github.com/JorLOrT/biblioteca) · Catálogo y préstamos**  
  Aplicación con arquitectura en capas y vistas para lectores y bibliotecarios. `Python` · `Flask` · `SQLite`
- **[ADA](https://github.com/JorLOrT/ADA) · Análisis de redes**  
  Proyecto académico en equipo para construir y analizar grafos de relaciones a partir de datos procesados por lotes. `Python` · `NumPy` · `igraph`

## Proyectos privados

### Plataforma de operaciones industriales

Centraliza los despachos, el inventario de productos y el abastecimiento de combustible. Permite consultar existencias, registrar cargas de combustible y seguir las horas de uso de la maquinaria por equipo. Incluye un panel operativo, permisos por rol y un historial de cambios para auditoría. El sistema usa Angular, Spring Boot y PostgreSQL, con migraciones de base de datos versionadas mediante Flyway.

### Gestión de flotas y costos por obra

Digitaliza el registro diario de vehículos asignados a distintas obras. Reúne kilometraje, horas de uso y gastos por combustible o mantenimiento en un mismo historial, junto con los catálogos de conductores, supervisores y vehículos. Permite configurar tarifas por jornada o por hora, conservar su historial y recalcular los registros afectados cuando cambia una tarifa.

### Administración escolar y control de caja

Reúne la gestión de matrículas, pensiones y descuentos con el registro de ingresos y egresos. El personal administrativo puede consultar saldos pendientes, identificar cuotas vencidas y preparar recordatorios por WhatsApp para los apoderados. Los permisos configurables y la auditoría permiten controlar quién accede a cada módulo y consultar qué cambios se hicieron.

### Inscripciones, alojamiento y check-in para eventos

Importa inscripciones desde formularios, normaliza los datos y detecta registros duplicados en cargas sucesivas. El equipo organizador puede asignar habitaciones arrastrando participantes en un tablero, validar la capacidad en el momento o generar una asignación automática con reglas configurables. La aplicación también registra pagos, controla el check-in y exporta listados de inscritos y ocupación a Excel.

### Sitio corporativo bilingüe con catálogo técnico

Presenta productos y especificaciones técnicas en español e inglés. Incluye fichas de producto, artículos, un formulario de contacto e imágenes adaptadas al tamaño de la pantalla. El sitio usa Angular con renderizado en servidor y prerenderizado de páginas, además de datos estructurados y un mapa del sitio que se actualiza al generar el sitio.

### Juego educativo multijugador para el aula

Combina una pantalla proyectada con un mando web para que los estudiantes respondan desde sus celulares. Cada opción corresponde a un carril y, al terminar el tiempo de respuesta, la carrera muestra la consecuencia de cada elección. El docente puede iniciar, pausar o avanzar la partida desde un panel independiente. Al finalizar se muestran un podio y una clasificación general.

### Aplicación colaborativa en tiempo real

Permite crear una sesión, compartir su acceso y sincronizar contadores individuales y totales entre varios celulares. Incluye votaciones, clasificaciones e historial por sesión. Las actualizaciones se propagan por WebSockets y los incrementos se aplican en una sola operación de base de datos, de modo que dos respuestas simultáneas cuenten correctamente.

### Sorteos en vivo con resultados verificables

Importa boletos desde CSV, permite configurar premios y aplica reglas como excluir boletos ganadores o limitar los premios por participante. Ofrece modos de ruleta y tómbola para proyectar el sorteo. La selección usa aleatoriedad criptográfica y registra el resultado antes de mostrar la animación. El acta descargable permite comprobar de forma independiente la integridad del registro.

### Aplicación móvil web para seguimiento de entrenamientos

Convierte una rutina de entrenamiento en una experiencia guiada, con registro por serie de peso, repeticiones y esfuerzo percibido. Incluye un temporizador de descanso, sustituciones de ejercicios y sugerencias de progresión a partir de la última sesión. Las gráficas muestran cambios en volumen y carga a lo largo de las semanas. La aplicación se puede instalar desde el navegador como PWA.

## Tecnologías

- **Interfaces web** · React, Angular, JavaScript y TypeScript.
- **Backend y datos** · Python, FastAPI, Flask, Node.js, Express, NestJS, PostgreSQL, MongoDB y SQLite.
- **Tiempo real y despliegue** · WebSockets, Redis, Docker y Docker Compose.
