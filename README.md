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

### Gestión contable, cobranzas y cuentas por pagar

Reúne facturas de venta, facturas de proveedores y movimientos bancarios, y enlaza cada cobro o pago con el comprobante que le corresponde. Lee los comprobantes electrónicos en XML, descarga cada mañana los registros de compras y ventas de la autoridad tributaria y señala lo que no cuadra con lo registrado. Incluye flujo de caja por semana, detracciones, factoring, estado de resultados de gestión y una previsión de impuestos con sus fechas. Usa Angular, Spring Boot y PostgreSQL.

### Control de existencias en varios almacenes

Lleva el stock de producto terminado, repuestos e insumos en almacenes distintos, por producto y tipo de empaque. Cada despacho descuenta existencias, y los envíos entre almacenes quedan en camino hasta que se reciben, completos o por partes. Los ingresos del día se registran en bloque, los ajustes exigen un motivo y se rechazan los registros que dejarían el stock en negativo. El sistema avisa cuando un artículo llega a su mínimo.

### Control de flota y seguimiento de viajes

Centraliza vehículos, conductores, viajes e historial de taller, con avisos antes de que venza un documento. Cruza las alertas del GPS con los lugares registrados para saber cuándo salió cada camión, cuándo llegó y cuánto tiempo permaneció en el destino. Los conductores usan una PWA pensada para el celular: consultan sus viajes, reportan incidencias y pueden registrar datos sin señal, que se envían al recuperar la conexión.

### Recepción de tickets de balanza con escaneo

Permite que el conductor fotografíe la guía y el ticket de pesaje desde su celular. La cámara muestra un marco con la forma del papel y revisa en vivo la luz, el movimiento y las esquinas. Un modelo de IA lee la imagen en segundo plano, anota el peso y avisa si algo no coincide con lo registrado; después, la oficina lo confirma. Si el viaje todavía no existe en el sistema, el ticket queda en espera y se enlaza cuando se registra.

### Control de combustible y mantenimiento de maquinaria

Registra pedidos, ingresos y consumo de combustible por equipo. Las facturas se cargan con una foto, a partir del código QR y de la lectura automática de la imagen. Compara lo facturado con las recargas que mide el sensor del vehículo y calcula el rendimiento en kilómetros por galón. También guarda las horas de uso de cada máquina, rechaza lecturas que se cruzan y propone el siguiente mantenimiento según su frecuencia.

### Jornadas y pagos de personal

Reemplaza las hojas de cálculo con las que se preparaban los pagos semanales y mensuales. Propone cada línea a partir de jornadas, viajes y horas de máquina ya registradas, con tarifas por persona que conservan su vigencia por fecha. Maneja adelantos, descuentos y viáticos. Al cerrar un periodo, sus pagos quedan bloqueados, y el resultado se exporta a Excel y PDF.

### Asistente de operaciones por Telegram y correo

Responde consultas sobre despachos, existencias, saldos y flota desde un bot de Telegram, con tablas y gráficos generados en el servidor. Envía resúmenes programados y alertas, respeta los permisos de cada usuario y reduce los avisos durante la noche. Un segundo proceso lee buzones de correo en modo de solo lectura e incorpora facturas, órdenes de compra y constancias bancarias sin volver a digitarlas.

### Modelos 3D interactivos de maquinaria industrial

Convierte planos y manuales técnicos en visores 3D que se abren en el navegador. Permiten rotar el equipo, ver su interior en corte, separar sus piezas y consultar la ficha de cada componente. Incluyen simuladores orientativos de operación, tablas de mantenimiento y un visor de planos. Están hechos con Three.js.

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

### Planificación de carga lectiva universitaria

Proyecto en equipo para definir qué cursos y grupos abre cada carrera y qué docentes los dictan. Interpreta rangos pegados desde Excel o Google Sheets, señala las filas que no entiende y permite dividir o fusionar grupos. Valida los límites de horas por docente, evita ediciones simultáneas y guarda cada cambio como una versión que se puede restaurar. Usa Google Apps Script y Alpine.js, con los datos en Google Sheets.

### Plataforma de mentoría entre estudiantes

Proyecto académico en equipo que conecta a estudiantes con mentores por curso y periodo. Reúne solicitudes, disponibilidad, sesiones, tareas con calificación, mensajes y evaluaciones, con vistas distintas para mentores, estudiantes y administradores. Usa Angular, Spring Boot y PostgreSQL.

### Juego de acción para practicar verbos en inglés

Juego 2D por oleadas, desarrollado en equipo, en el que cada ataque se potencia al conjugar bien un verbo. Un modelo de dominio estima qué formas conoce cada jugador para elegir las siguientes y ajustar la dificultad. Tiene cinco niveles con jefes, 171 verbos con audio de pronunciación y perfiles guardados en SQLite. Funciona sin conexión y está hecho con Unity y C#.

### Buscador de contrataciones públicas

Aplicación local para quienes quieren empezar a venderle al Estado peruano. Procesa los datos abiertos de contrataciones y muestra qué compran las entidades, quién gana, a qué precio y con cuántos competidores. Incluye una guía paso a paso para postular y una lista que indica qué requisito falta para cada oportunidad. Está hecha en Python y SQLite, sin dependencias externas.

### Boletines digitales interactivos con WebGL

Dos propuestas para el boletín semestral de una carrera universitaria. La primera, desarrollada en equipo, es un tablero 3D en el que la cámara vuela entre secciones; la segunda es una revista con transiciones y distorsiones sobre las fotografías. Ambas tienen una versión de lectura para equipos sin WebGL y reducen el movimiento si el usuario lo prefiere. Usan Three.js, Astro y GSAP.

### Sitios web optimizados para buscadores

Páginas de presentación para un centro educativo y un estudio de software, este último en equipo y en dos idiomas. Son sitios estáticos y ligeros, con imágenes adaptadas a cada pantalla, datos estructurados y contacto directo por WhatsApp.

### Invitaciones digitales para eventos

Página para compartir por enlace, con cuenta regresiva, música, galería de fotos, mapa para llegar y confirmación de asistencia por WhatsApp. Está pensada para abrirse desde el celular.

### Videos educativos animados con código

Animaciones infantiles con estilo de papel recortado sobre el sistema solar, la fotosíntesis y la empatía. Personajes, escenarios y cámara se dibujan con Swift y Core Graphics, y los movimientos de la boca siguen la voz de cada canción.

## Tecnologías

- **Interfaces web** · React, Angular, JavaScript y TypeScript.
- **3D y videojuegos** · Three.js, Unity y C#.
- **Backend y datos** · Java, Spring Boot, Python, FastAPI, Flask, Node.js, Express, NestJS, PostgreSQL, MongoDB y SQLite.
- **Automatización** · Google Apps Script.
- **Tiempo real y despliegue** · WebSockets, Redis, Docker y Docker Compose.
