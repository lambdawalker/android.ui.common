# Recetas

Combina ContentCard y SectionHeading para contenido personalizado, o usa ActionCard para una acción principal. `CatalogScreen.headerActions` permite agregar Ajustes: la aplicación proporciona textos localizados, iconos y navegación. Configura explícitamente `showEmptyState` y `emptyState`.

Coloca los componentes dentro del MaterialTheme de la aplicación. Los colores, la tipografía y las formas provienen de ese tema. Personaliza Modifier, el relleno y la separación de ContentCard, y el ancho e insets de CatalogScreen. No uses el tema del ejemplo dentro de la biblioteca.

En Auth, conserva Verificar y Reenviar en el marco existente. CodeVerificationCard contiene la tarjeta; sus acciones permiten cambiar la dirección o iniciar sesión. El controlador conserva los enlaces de correo, los plazos de reenvío, los límites de intentos y el estado de espera/error. La extracción no modifica el protocolo.

## Lista de demostraciones del ejemplo

Instala el módulo no publicable `:app` con `./gradlew :app:installDebug` y abre **UI Common**.
La pantalla inicial tiene una tarjeta por módulo y **Ajustes de la aplicación** solo en esta página.
**Demos de verificación de código** abre Demo de estados, Demo de entrada simple y Resumen del destinatario.
**Demos de Demo Common** abre Tarjeta de acción, Contenido y encabezados, y Estado vacío.
Pulsa el botón Abrir de cada tarjeta para entrar en un módulo o iniciar una demo. Atrás de la cabecera y del sistema regresan un nivel
cada vez y conservan la posición de cada lista. Las subpáginas tienen una barra con Atrás;
los controles de estado permanecen fijos abajo en Demo de estados.

| Demostración | Componentes e interacción |
| --- | --- |
| Demo de estados | `CodeVerificationCard`; escribir/pegar, simular un error con Verificar, recorrer Listo/Error/Ocupado/Deshabilitado o Restablecer |
| Demo de entrada simple | `OneTimeCodeField`; pegado explícito, selección, edición y Restablecer |
| Tarjeta de acción | `ActionCard`; alternar la etiqueta mediante su callback |
| Contenido y encabezados | `ContentCard` con `SectionHeading` y texto de ejemplo |
| Resumen del destinatario | `VerificationRecipientRow` con dirección sintética y estado proporcionado por el host |
| Estado vacío | `CatalogScreen.showEmptyState` y `EmptyStateCard` |

`CatalogScreen` proporciona la pantalla de módulos; las subpáginas usan estructuras propias del ejemplo. La navegación y el estado
pertenecen solo a la aplicación de ejemplo. Girar el dispositivo conserva el ejemplo seleccionado
y su estado; salir y volver a abrirlo empieza de nuevo. La verificación es local y no envía correo.
Los textos están disponibles en inglés y español. No hace falta publicar la biblioteca para ejecutar
este cambio de la aplicación de ejemplo.
