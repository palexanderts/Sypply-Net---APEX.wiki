# 🧩 GET_HTML_WARNING_LABEL

Componente HTML reutilizable para mostrar mensajes de advertencia o información importante dentro del sistema.

---

## 📌 Información General

| Propiedad | Valor |
|----------|-------|
| Nombre del Objeto | Warning Label |
| Origen | Función PL/SQL `GET_HTML_WARNING_LABEL` |
| Documentación DB | https://github.com/palexanderts/Sypply-Net---DB/wiki/GET_HTML_WARNING_LABEL |
| Tipo | HTML Message Component |
| Clase CSS Principal | [`.message-box`](https://github.com/palexanderts/Sypply-Net---APEX/wiki/Objetos-CSS) |
| Clase CSS Secundaria | [`.indicators_warn`](https://github.com/palexanderts/Sypply-Net---APEX/wiki/Objetos-CSS) |
| Caso de Uso | Mostrar alertas visuales cuando se requiere resaltar información importante al usuario |

---

## 📝 Descripción

Este componente genera dinámicamente un contenedor visual de advertencia que incluye un título fijo **"Importante:"** y un mensaje variable recibido como parámetro.

Se utiliza principalmente para:

- Advertencias funcionales
- Indicadores de riesgo
- Información crítica en procesos
- Validaciones relevantes

---

## 💻 Estructura HTML Generada

```html
<div class="message-box indicators_warn">
   <strong>Importante:</strong>
   <br>
   {TEXTO_DINAMICO}
</div>
