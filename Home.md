📘 Workly - GitHub Wiki

🧭 Índice
	•	[Visión General](https://github.com/MacaquinhoPro/WorklyFinal/wiki/_new#visi%C3%B3n-general)
	•	[Arquitectura del Proyecto](https://github.com/MacaquinhoPro/WorklyFinal/wiki/_new#arquitectura-del-proyecto)
	•	[Tecnologías Usadas](https://github.com/MacaquinhoPro/WorklyFinal/wiki/_new#tecnolog%C3%ADas-usadas)
	•	[Estructura de Carpetas](https://github.com/MacaquinhoPro/WorklyFinal/wiki/_new#estructura-de-carpetas)
	•	[Instalación y Ejecución](https://github.com/MacaquinhoPro/WorklyFinal/wiki/_new#instalaci%C3%B3n-y-ejecuci%C3%B3n)
	•	[Funciones Principales](https://github.com/MacaquinhoPro/WorklyFinal/wiki/_new#funciones-principales)
	•	[Firebase: Configuración y Uso](https://github.com/MacaquinhoPro/WorklyFinal/wiki/_new#firebase-configuraci%C3%B3n-y-uso)
	•	[Manejo de Entrevistas](https://github.com/MacaquinhoPro/WorklyFinal/wiki/_new#manejo-de-entrevistas)
	•	[Notificaciones con Expo](https://github.com/MacaquinhoPro/WorklyFinal/wiki/_new#notificaciones-con-expo)
	•	[Control de Accesos y Autenticación](https://github.com/MacaquinhoPro/WorklyFinal/wiki/_new#control-de-accesos-y-autenticaci%C3%B3n)
	•	[Publicación en Tiendas](https://github.com/MacaquinhoPro/WorklyFinal/wiki/_new#publicaci%C3%B3n-en-tiendas)
	•	[Próximas Mejoras](https://github.com/MacaquinhoPro/WorklyFinal/wiki/_new#pr%C3%B3ximas-mejoras)

⸻

📌 Visión General

Workly es una aplicación móvil orientada a la gestión de procesos de selección laboral. Conecta postulantes y empleadores, permitiendo:
	•	Publicar ofertas de trabajo.
	•	Postularse a trabajos.
	•	Programar entrevistas.
	•	Enviar notificaciones automáticas.
	•	Gestionar contrataciones desde la app.

⸻

🧱 Arquitectura del Proyecto

Frontend:
	•	React Native (Expo)
	•	Navegación: React Navigation
	•	Manejo de estado: Context API

Backend & Servicios:
	•	Firebase Authentication
	•	Firebase Firestore
	•	Firebase Storage
	•	Firebase Realtime Database (en funciones específicas)

Estructura modular por pantallas y funcionalidades.

⸻

🛠️ Tecnologías Usadas
	•	React Native (Expo)
	•	Firebase (Auth, Firestore, Storage, RTDB)
	•	TypeScript
	•	@react-native-community/datetimepicker
	•	Expo Notifications
	•	Expo Router
	•	react-native-safe-area-context
	•	Tailwind CSS (opcional para estilo)
	•	ESLint + Prettier (formateo)

⸻

🔍 Funciones Principales
	•	Registro e inicio de sesión con validaciones.
	•	Publicación de ofertas laborales (empleadores).
	•	Postulación a trabajos (usuarios).
	•	Gestión de entrevistas (fecha, hora y validación de 15 min).
	•	Rechazo y eliminación automática del postulante.
	•	Scroll y UI fluida para visualizar aplicaciones.
	•	Notificaciones programadas con expo-notifications.

⸻

🔐 Firebase: Configuración y Uso
	•	Auth: Para login y registro.
	•	Firestore: Gestión de usuarios, trabajos y postulaciones.
	•	Storage: Para subir imágenes (foto de perfil, imágenes de trabajo).
	•	Realtime Database: En algunas funcionalidades en tiempo real (p.ej., luces o smart tools si hay integración futura).

⸻

📅 Manejo de Entrevistas
	•	Validación de horario (no se pueden agendar entrevistas en un rango de 15 min).
	•	Al rechazar un candidato se desactiva su botón y se elimina de la lista.
	•	Calendario y reloj integrados con @react-native-community/datetimepicker.
	•	Compatibilidad ajustada para iOS (visibilidad en modo oscuro).

⸻

🔔 Notificaciones con Expo

Se usan expo-notifications para:
	•	Recordatorios de entrevistas.
	•	Confirmaciones de postulación.
	•	Alertas en cambios de estado.

Cada notificación se agenda utilizando Notifications.scheduleNotificationAsync.

⸻

🔑 Control de Accesos y Autenticación
	•	Uso de Context API para mantener sesión activa.
	•	Control de navegación según rol (empleador vs postulante).
	•	Validaciones fuertes en registro (campos obligatorios, correos únicos).

⸻

🛒 Publicación en Tiendas
	•	Apple App Store: requiere compra de licencia de $99 USD/año.
	•	Google Play Store: pago único de 180.000 COP (~$25 USD).
	•	App optimizada para M1 y testeo en dispositivos físicos y emuladores.

⸻

🧩 Próximas Mejoras
	•	Filtros avanzados por categoría y ubicación.
	•	Chat en tiempo real entre empleador y postulante.
	•	Dashboard de estadísticas de postulaciones.
	•	Soporte para múltiples idiomas.
	•	Código QR para entrevistas presenciales.
