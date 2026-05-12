# LabTec - Sitio Web Institucional

![LabTec](https://img.shields.io/badge/LabTec-v1.0-blue) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

Sitio web institucional moderno y profesional para **LabTec**, un laboratorio de computación especializado en formación profesional en tecnología e informática.

## 📋 Descripción del Proyecto

LabTec es un centro de formación profesional que ofrece programas especializados en:
- Programación Web
- Python Avanzado
- Bases de Datos
- Administración de Redes
- Ciberseguridad
- Administración de Servidores

El sitio web proporciona información completa sobre los servicios, instalaciones, equipo profesional y facilidades para reservar espacios en el laboratorio.

## 🎯 Características Principales

✅ **Diseño Responsive** - Funciona perfectamente en dispositivos móviles, tablets y desktops
✅ **Paleta de Colores Corporativa** - Tonos azules que transmiten confianza profesional
✅ **7 Páginas Funcionales** - Navegación completa e intuitiva
✅ **Formularios Interactivos** - Contacto y reservación con validación
✅ **Banner de Cookies** - Cumplimiento de regulaciones de privacidad
✅ **Animaciones Suaves** - Efectos visuales profesionales
✅ **Código Limpio** - Bien comentado y organizado

## 📁 Estructura de Carpetas

```
TrabajoFinal-Website-JLCC/
│
├── index.html                 # Página de inicio
├── css/
│   └── styles.css            # Estilos completos (500+ líneas)
├── js/
│   └── main.js               # Funcionalidades JavaScript (300+ líneas)
├── pages/
│   ├── nosotros.html         # Página del equipo (3 miembros)
│   ├── servicios.html        # Servicios y programas
│   ├── equipamiento.html     # Infraestructura y equipamiento
│   ├── beneficios.html       # Ventajas y testimonios
│   ├── reservar.html         # Formulario de reservación
│   └── contacto.html         # Formulario de contacto
├── img/                      # Carpeta para imágenes (vacía en demo)
└── README.md                 # Este archivo

```

## 🛠️ Tecnologías Utilizadas

- **HTML5** - Estructura semántica y accesibilidad
- **CSS3** - Diseño responsive, variables CSS, flexbox, grid
- **JavaScript Vanilla** - Sin dependencias externas
- **Font Awesome 6.4.0** - Iconografía profesional
- **Google Fonts** - Tipografía consistente

## 🎨 Paleta de Colores

| Color | Código | Uso |
|-------|--------|-----|
| Azul Oscuro | `#0d2845` | Header, footer, textos principales |
| Azul Medio | `#1a4d7a` | Transiciones y destacados |
| Azul Claro | `#2a7fc9` | Bordes, botones e iconos |
| Azul Brillante | `#0099ff` | Efectos hover |
| Blanco | `#ffffff` | Fondos principales |
| Gris Claro | `#f8f9fa` | Fondos alternados |

## 📱 Puntos de Quiebre Responsive

- **480px** - Móviles pequeños
- **768px** - Tablets
- **1200px** - Ancho máximo para desktops

## ✨ Funcionalidades JavaScript

### 1. Menú Móvil
- Toggle del menú en dispositivos móviles
- Cambio dinámico de iconos (hamburguesa ↔ cerrar)
- Cierre automático al seleccionar un enlace

### 2. Banner de Cookies
- Almacenamiento local (localStorage)
- Aparición automática si no ha sido aceptado
- Desaparición permanente después de aceptar

### 3. Animaciones al Scroll
- Detección de elementos visibles (IntersectionObserver)
- Animación fade-in progresiva
- Mejora la experiencia visual

### 4. Formularios
- **Formulario de Contacto**: nombre, email, asunto, mensaje
- **Formulario de Reservación**: datos personales, laboratorio, fecha, hora
- Validación de emails con regex
- Notificaciones toast personalizadas

### 5. Scroll Suave
- Enlaces internos con comportamiento smooth
- Navegación mejorada entre secciones

## 🚀 Cómo Ejecutar

### Opción 1: Abrir directamente en el navegador
```bash
# Navega a la carpeta y abre con doble clic:
index.html
```

### Opción 2: Usar un servidor local (Python)
```bash
# Python 3
python -m http.server 8000

# Luego abre en el navegador:
http://localhost:8000
```

### Opción 3: Usar un servidor local (Node.js)
```bash
# Si tienes http-server instalado
http-server

# O con Live Server en VS Code
# Instala la extensión "Live Server" y haz clic derecho > Open with Live Server
```

## 👥 Equipo de LabTec

| Nombre | Posición | Responsabilidades |
|--------|----------|------------------|
| **José Luis Calle C.** | Coordinador del Laboratorio | Dirección estratégica, gestión administrativa |
| **Juan Pérez** | Soporte Técnico | Mantenimiento de equipos, asistencia técnica |
| **Elmer Tudela** | Soporte Técnico | Infraestructura, redes, administración de sistemas |

## 📞 Información de Contacto

- **Teléfono:** +591 (2) 123-4567
- **Email:** info@labtec.edu.bo
- **Ubicación:** La Paz, Bolivia

## 🕐 Horarios de Atención

- **Lunes a Viernes:** 08:00 AM - 06:00 PM
- **Sábado:** 09:00 AM - 01:00 PM
- **Domingo:** Cerrado

## ⚖️ Aviso Legal

**⚠️ DEMOSTRACIÓN:** Este es un sitio web de demostración (ficticio) creado para propósitos educativos. No representa una institución real. Todos los datos, contactos e información presentados son ficticios.

## 📋 Páginas del Sitio

### 1. **Inicio** (`index.html`)
- Presentación de LabTec
- Descripción de qué somos
- Servicios principales destacados
- Call-to-action para contacto y reservación

### 2. **Nosotros** (`pages/nosotros.html`)
- Presentación del equipo de 3 profesionales
- Descripción de roles y responsabilidades
- Valores corporativos (Innovación, Calidad, Compromiso, Integridad)

### 3. **Servicios** (`pages/servicios.html`)
- 6 programas de capacitación detallados
- 3 modalidades de aprendizaje (Presencial, Flex, Empresarial)
- Descripción de cada programa

### 4. **Equipamiento** (`pages/equipamiento.html`)
- 6 tipos de equipos disponibles
- Especificaciones técnicas detalladas
- Infraestructura completa del laboratorio

### 5. **Beneficios** (`pages/beneficios.html`)
- 6 ventajas principales de estudiar en LabTec
- Testimonios de estudiantes
- Calificaciones (estrellas de 5)

### 6. **Reservar Laboratorio** (`pages/reservar.html`)
- Formulario completo de reservación
- Selección de laboratorio, fecha, hora
- Información sobre proceso de reserva

### 7. **Contacto** (`pages/contacto.html`)
- Formulario de contacto interactivo
- Información de ubicación y horarios
- Redes sociales
- Mapa de ubicación (placeholder)

## 🎓 Variables CSS Utilizadas

El proyecto implementa un sistema robusto de variables CSS para mantener consistencia:

```css
:root {
    --color-primary-dark: #0d2845;
    --color-primary-medium: #1a4d7a;
    --color-primary-light: #2a7fc9;
    --color-accent: #0099ff;
    --transition: all 0.3s ease;
    --shadow-md: 4px 6px 12px rgba(13, 40, 69, 0.15);
    /* ...más variables */
}
```

## 🔐 Seguridad y Validación

- ✅ Validación de emails con expresiones regulares
- ✅ Validación de fechas (no permite fechas pasadas)
- ✅ Campos requeridos en formularios
- ✅ Notificaciones de error claras
- ✅ Banner de cookies para consentimiento

## 📊 Características de Accesibilidad

- Etiquetas HTML semánticas (`<header>`, `<nav>`, `<main>`, `<footer>`)
- Atributos `alt` para iconos de Font Awesome
- Contraste de colores suficiente
- Estructura jerárquica clara de encabezados

## 📝 Notas de Desarrollo

- Todo el CSS está contenido en un único archivo para facilitar mantenimiento
- JavaScript es vanilla (sin frameworks) para máxima compatibilidad
- Los formularios muestran notificaciones sin envío real al servidor
- El sitio es completamente funcional sin dependencias de backend

## 🎨 Personalización

Para personalizar el sitio:

1. **Colores:** Modifica las variables CSS en `css/styles.css` (línea 1-20)
2. **Contenido:** Edita el HTML en cada página
3. **Funcionalidades:** Modifica `js/main.js`
4. **Tipografía:** Cambia la familia de fuentes en `body { font-family: ... }`

## 📄 Licencia

Este proyecto es de demostración con propósitos educativos.

## ✅ Checklist de Requisitos Completados

- ✅ 7 páginas funcionales (Inicio, Nosotros, Servicios, Equipamiento, Beneficios, Contacto, Reservar)
- ✅ Equipo de 3 profesionales identificados
- ✅ HTML5, CSS3 y JavaScript Vanilla
- ✅ Diseño responsive (mobile-first)
- ✅ Paleta de colores corporativa (azules y blancos)
- ✅ Font Awesome para iconografía
- ✅ Código limpio y bien comentado
- ✅ Estructura organizada en carpetas (/css, /js, /pages)
- ✅ Banner de cookies con disclaimer ficticio
- ✅ README.md explicativo

---

**Desarrollado con ❤️ para LabTec**
