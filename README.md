# Hotel Los Portales

Sitio web de un hotel ficticio, hecho como trabajo escolar. Historia, dirección, teléfono y precios son de ejemplo.

Es un sitio estático (HTML, CSS y JavaScript en `index.html`, fotos en `img/`), publicado con GitHub Pages.

## Secciones

- Inicio, historia del hotel, habitaciones y cabañas, servicios
- Galería con carrusel
- Tienda de souvenirs con bolsa y total
- Formulario de reserva con validación y cálculo de noches (demostración: no envía datos)
- Mi cuenta: registro e inicio de sesión con usuario y contraseña, historial de reservaciones, reservar de nuevo con las mismas opciones, modificar y cancelar
- Preguntas frecuentes
- **Recepción** (`recepcion.html`): registro del huésped al llegar, con nombre, identificación oficial, teléfono, correo, número de personas, tipo de habitación, fechas y firma. Tres formas: con reservación (buscar por folio, nombre o correo y confirmar datos), registro digital y ficha en papel imprimible. Lista de huéspedes registrados con comprobante para imprimir.

Las cuentas, reservaciones y registros son una demostración: se guardan en el navegador de cada visitante (localStorage), con la contraseña derivada con PBKDF2-SHA-256 y sal aleatoria. No hay servidor, así que no sirven como cuentas reales ni se comparten entre dispositivos.

## Fotografías

Todas de [Unsplash](https://unsplash.com), usadas con la [Licencia de Unsplash](https://unsplash.com/license): Regina_regit_colorem, Gunnar Ridderström, Zachary Kyra-Derksen, Sofie D., Sven Brandsma, Wes Hicks, Juliana Morales Ramírez, Deconovo, Frederick Shaw, Lili Kovac, Nikolay Smeh, Cory Mogk, Point3D Commercial Imaging, Patrik László, Nahima Aparicio y Serafima Lazarenko.
