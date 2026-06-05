# Benjamin mini - Especificaciones Técnicas (Parodia de Apple)

Este proyecto es una landing page interactiva y responsiva que parodia el estilo visual minimalista y premium de las páginas de especificaciones de productos de Apple (como el iPad mini), personalizada para celebrar el nacimiento de un bebé llamado **Benjamín**.

## 🚀 Características Visuales y de Diseño

- **Navegación Premium Frosted-Glass**: Barra superior fija con efecto de desenfoque translúcido (`backdrop-filter: blur(20px)`) fiel al estilo de Apple.
- **Renders de Dispositivos Personalizados**: Integración de mockups de iMac e iPad que muestran la fotografía de Benjamín integrada en las pantallas.
- **Diseño Ultra-Responsivo**: Adaptabilidad completa para móviles, tabletas y ordenadores de escritorio usando CSS Flexbox y CSS Grid.
- **Micro-interacciones Interactivas**:
  - Animación de rotación 3D al hacer clic en el logotipo.
  - Efecto flip en 3D en la tarjeta de calendario del "10 de Septiembre" que revela una alerta del nacimiento.
  - Alertas interactivas al hacer clic en cada una de las "Built-in Apps" para detallar su función con un tono humorístico.
  - Efectos hover y de elevación de tarjetas en la sección de especificaciones técnicas.
- **Iconografía Vectorial (SVG)**: Iconos nítidos a cualquier resolución para las aplicaciones integradas y el blueprint (esquema técnico) interactivo del bebé.

## 🛠️ Tecnologías Utilizadas

- **Estructura**: HTML5 semántico.
- **Estilos**: Vanilla CSS3 utilizando variables de diseño, degradados fluidos y transiciones cúbicas personalizadas.
- **Interactividad**: JavaScript puro (Vanilla JS).
- **Tipografía**: Fuente "Inter" importada desde Google Fonts integrada con el sistema de fuentes nativas de Apple.

## 📂 Estructura del Proyecto

```text
WebBenja/
├── index.html     # Estructura del contenido y scripts interactivos
├── styles.css     # Estilos globales y diseño responsivo
├── README.md      # Documentación del repositorio
└── assets/        # Recursos gráficos del proyecto
    ├── imac_baby.png  # Render de iMac mostrando a Benjamín
    └── ipad_baby.png  # Render de iPad sosteniendo la foto de Benjamín
```

## 💻 Ejecución en Local

No requiere de compiladores ni dependencias externas. Puedes verlo directamente:

1. **Abrir el archivo directamente**: Haz doble clic sobre `index.html` para abrirlo en tu navegador favorito.
2. **Servidor local rápido**:
   - Con Python: `python -m http.server 8000`
   - Con NodeJS: `npx http-server`
   - Abre `http://localhost:8000` (o el puerto correspondiente) en tu navegador.

## 📦 Subir a Git (Instrucciones Rápidas)

Para iniciar este repositorio en GitHub u otra plataforma de Git:

```bash
# Inicializar repositorio git
git init

# Agregar los archivos
git add .

# Crear el primer commit
git commit -m "feat: lanzamiento inicial de Benjamin mini landing page al estilo Apple"

# Conectar con tu repositorio remoto y subir
git remote add origin <URL_DE_TU_REPOSITORIO>
git branch -M main
git push -u origin main
```
