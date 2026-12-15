# RescateGest - UI Kit (CSS3 Puro + PureCSS)

Biblioteca de componentes de interfaz de usuario (**UI Kit**) reutilizables desarrollada en **CSS3 puro**, complementada con la base estructural de **PureCSS 3.1.0**, diseñada para el **Sistema de Control de Rescates y Adopciones Animales**.
---

## Estructura del Proyecto

* `index.html`: Archivo principal con la demostración funcional e interactiva de todos los componentes en contexto.
* `style.css`: Hoja de estilos organizada con variables globales (`:root`), reset de modelo de cajas (`box-sizing: border-box`) y clases modulares reutilizables.
* `README.md`: Documentación técnica y guía básica de uso de los componentes.

---

## 1. Configuración del Design System (`:root`)

La paleta de colores institucionales está centralizada en el selector `:root` dentro de `style.css` para facilitar el mantenimiento y la consistencia visual:

| Variable CSS | Valor | Uso en el sistema |
| :--- | :--- | :--- |
| `--primario` | `#204131` | Encabezados, bordes activos y botón primario |
| `--secundario` | `rgb(28, 126, 157)` | Botón secundario y acciones informativas |
| `--exito` | `rgb(150, 140, 52)` | Estados favorables, adopciones y urgencia baja |
| `--advertencia` | `rgb(208, 219, 217)` | Alertas preventivas y urgencia media |
| `--error` | `rgb(132, 184, 35)` | Botón de peligro, emergencias y urgencia alta |
| `--borde` | `#e5ece8` | Fondo y contorno de tarjetas principales |

---

## 2. Guía Básica de Uso de los Componentes

### A. Botones (`pure-button`)
Combine la clase base `.pure-button` con la variante de acción correspondiente. Todos incluyen estados visuales para `:hover` y `:focus`:

```html
<div class="grupo-botones">
  <!-- Acción principal -->
  <button type="submit" class="button-primary pure-button">Guardar Rescate</button>

  <!-- Acción secundaria -->
  <button type="button" class="button-secondary pure-button">Ver Historial</button>

  <!-- Acción de peligro / emergencia -->
  <button type="button" class="button-error pure-button">Reportar Emergencia</button>

  <!-- Variantes adicionales -->
  <button type="button" class="button-success pure-button">Aprobar Adopción</button>
  <button type="reset" class="button-warning pure-button">Limpiar Campos</button>
</div>
