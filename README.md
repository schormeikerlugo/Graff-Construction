# Graff Construction

Sitio web moderno y profesional diseñado para **Graff Construction**, orientado a resaltar los servicios de construcción, métodos de trabajo y detalles de contacto corporativos mediante una experiencia fluida, rápida y de alto impacto visual (en formato *Landing Page* / Portafolio).

## 🚀 Tecnologías Usadas

- **[Astro](https://astro.build/)**: Framework elegido para lograr un tiempo de carga ultra rápido, aprovechando su arquitectura basada en islas y generación de sitios orientada a contenido.
- **[Tailwind CSS v4](https://tailwindcss.com/)**: Empleado (vía Vite) para la maquetación y la implementación de un sistema de diseño consistente, adaptativo y utilitario de forma directa en el código.
- **CSS Avanzado**: Diseño meticuloso con soporte para efectos *glassmorphism*, animaciones sutiles, variables complejas y grillas personalizadas integrados para elevar la estética por encima del promedio.
- **Vanilla JavaScript**: Usado de manera ligera e inteligente para la interactividad de la página y las animaciones ligadas al scroll (ej. rotación de tarjetas en la sección de procesos).
- **Vite**: Empaquetador extremadamente rápido empleado para el entorno de desarrollo y la optimización de los activos (assets) de producción.

## 📂 Estructura Principal del Proyecto

La aplicación utiliza la estructura nativa de componentes Astro para un mejor mantenimiento y escalabilidad del código. Entre los principales componentes visuales tenemos:

- `src/components/Hero.astro`: Pantalla de inicio con contenido multimedia.
- `src/components/About.astro`: Módulo acerca de la empresa.
- `src/components/Services.astro`: Catálogo de servicios disponibles.
- `src/components/Process.astro`: Animaciones interactiva detallando el proceso de la constructora.
- `src/components/Areas.astro`: Localidades o enfoques estructurales.
- `src/components/Contact.astro`: Formularios e información de contacto.

## 📦 Desarrollo Local

Para correr este proyecto en tu entorno local, asumiendo que usas Node.js (v22+):

1. Instalar las dependencias
```bash
npm install
```

2. Levantar el entorno de desarrollo en \`localhost\`
```bash
npm run dev
```

3. Construir para producción
```bash
npm run build
```
