# Página de Documentación: Parámetros Gráficos e Iconografía

## Descripción General
Esta página documenta el **uso estándar de iconos gráficos** dentro del sistema. Su objetivo es **unificar criterios visuales**, mejorar la experiencia de usuario (UX) y servir como referencia para desarrolladores, analistas funcionales y diseñadores UI/UX.

Los iconos aquí listados se utilizan en:
- Formularios
- Tablas
- Dashboards
- Flujos operativos
- Aplicaciones web y móviles

El set de iconos está basado en **Font Awesome** y extensiones personalizadas (`fam-*`).

---

## Repositorio Oficial de Iconos
El repositorio central de iconos utilizados en el sistema se encuentra en el siguiente enlace:

🔗 **Repositorio de Iconos:**  
https://oracleapex.com/ords/apex_pm/r/ut/icons

Este repositorio debe ser la **fuente única de referencia** para:
- Validar nombres de iconos
- Identificar nuevas clases disponibles
- Mantener consistencia visual entre módulos
- Evitar duplicidad o uso incorrecto de iconos

---

## Convenciones Generales
- Los iconos representan **acciones, entidades o estados**.
- Pueden combinarse múltiples iconos para indicar **estado + contexto**.
- Las clases `fam-is-success`, `fam-is-warning`, etc., representan **estados semánticos**.

---

## Catálogo de Iconos

| Uso                               | Icono / Clase CSS |
|------------------------------------|-------------------|
| Aplicar                            | `fa-check` |
| Aplicar a Todo                     | `fa-layers` |
| Almacén                            | `fa-store` |
| Asignación de Precios              | `fa-tags` |
| Cadena de Suministro               | `fa-workflow` |
| Calendario de Visitas              | `fa-calendar-week` |
| Cantidad Asignada                  | `fa-cubes fam-check fam-is-success` |
| Cantidad de Item                   | `fa-cubes` |
| Cantidad disponible                | `fa-cubes fam-clock fam-is-success` |
| Categoría de producto              | `fa-network-triangle` |
| Cliente                            | `fa-user` |
| Código de Producto                 | `fa-hashtag` |
| Comentarios                        | `fa-comment-o` |
| Compañia                           | `fa-building-o` |
| Configuración                      | `fa-gear` |
| Configuración Logistica            | `fa-line-map` |
| Creador                            | `fa-user` |
| Css                                | `fa-code` |
| Dirección                          | `fa-flag-pennant` |
| E-Comerce                          | `fa-store` |
| Empacado                           | `fa-package` |
| Entrega                            | `fa-package` |
| Enviado                            | `fa-truck` |
| Escasez de Productos               | `fa-package fa-anim-vertical-shake fam-minus fam-is-warning` |
| Estado                             | `fa-timeline-arrow` |
| Fecha de Cierre                    | `fa-calendar-lock` |
| Fecha de Publicación               | `fa-calendar-check-o` |
| Fecha de Recepción                 | `fa-calendar-arrow-down` |
| Formulario                         | `fa-forms` |
| Funcionalidad de Sistema           | `fa-puzzle-piece` |
| Gestión de Clientes                | `fa-address-card-o` |
| Gestión de Entregas a Clientes     | `fa-truck` |
| Gestión de Órdenes de Venta        | `fa-cart-full` |
| Gestionar                          | `fa-folder-edit` |
| Image                              | `fa-image` |
| Link Ref                           | `fa-file-brackets` |
| Localidad de Recepción             | `fa-store` |
| Logística de Productos             | `fa-th` |
| Logo                               | `fa-photo` |
| Mapa                               | `fa-map-o` |
| Marca                              | `fa-tags` |
| Monitor                            | `fa-desktop` |
| Pedido                             | `fa-ai-sparkle-generate-document` |
| Pendientes de Recibir              | `fa-traffic-light-stop` |
| Picking                            | `fa-clipboard-check` |
| Preferencias de Formularios        | `fa-window-wrench` |
| Producto                           | `fa-package` |
| Proveedor                          | `fa-hand-money-bag` |
| Publicación de Producto            | `fa-bullhorn` |
| Punto de Entrega                   | `fa-map-marker-shine-o` |
| Recibido                           | `fa-home` |
| Recibidos                          | `fa-home` |
| Regla de Recepción                 | `fa-timeline` |
| Renglón                            | `fa-code-group` |
| Sin Cantidad                       | `fa-cubes fam-clock fam-is-warning` |
| Sin Precio                         | `fa-tags fam-clock fam-is-warning` |
| Soporte y Ayuda                    | `fa-user-headset` |
| Suministro Acordado                | `fa-handshake-o` |
| Tipo de Dispositivo                | `fa-desktop` |
| TuRifa                             | `fa-ticket` |
| Ubicación de Producto              | `fa-map-marker-shine-o` |
| Visitas Comerciales                | `fa-handshake-o` |
| Web                                | `fa-globe` |





---

## Ejemplos de Uso en UI

```html
<i class="fa fa-cubes fam-clock fam-is-warning"></i> Sin cantidad
<i class="fa fa-tags fam-clock fam-is-warning"></i> Sin precio
<i class="fa fa-cubes fam-check fam-is-success"></i> Cantidad asignada
<i class="fa fa-truck"></i> Enviado
