# Guía de Contribución

¡Gracias por tu interés en contribuir a Excel & Power BI Tips! Esta guía te ayudará a entender cómo puedes colaborar con el proyecto.

## 🤝 Formas de Contribuir

### 1. Reportar Bugs
- Usa el sistema de issues de GitHub
- Describe el problema claramente
- Incluye pasos para reproducir el bug
- Menciona el navegador y sistema operativo

### 2. Sugerir Nuevas Funcionalidades
- Abre un issue con la etiqueta "enhancement"
- Describe la funcionalidad propuesta
- Explica por qué sería útil
- Proporciona ejemplos de uso

### 3. Agregar Nuevos Tips
- Tips de Excel: fórmulas, atajos, técnicas
- Tips de Power BI: DAX, modelado, visualización
- Mejores prácticas actualizadas
- Casos de uso reales

### 4. Mejorar el Código
- Optimizaciones de performance
- Mejoras en la accesibilidad
- Correcciones de CSS/JavaScript
- Responsive design

### 5. Mejorar la Documentación
- Correcciones en README.md
- Comentarios en el código
- Guías de uso
- Traducciones

## 📋 Proceso de Contribución

### 1. Fork del Repositorio
```bash
# Clona tu fork
git clone https://github.com/tu-usuario/tips-excel-power-bi.git
cd tips-excel-power-bi
```

### 2. Crear una Rama
```bash
# Crea una nueva rama para tu contribución
git checkout -b feature/nueva-funcionalidad
# o
git checkout -b fix/correccion-bug
# o
git checkout -b docs/mejora-documentacion
```

### 3. Realizar Cambios
- Mantén el estilo de código existente
- Agrega comentarios cuando sea necesario
- Prueba tus cambios en diferentes navegadores
- Asegúrate de que el diseño sea responsive

### 4. Commit de Cambios
```bash
# Agrega los archivos modificados
git add .

# Commit con mensaje descriptivo
git commit -m "Agrega tip sobre XLOOKUP en Excel"
```

### 5. Push y Pull Request
```bash
# Push a tu fork
git push origin feature/nueva-funcionalidad

# Crea un Pull Request en GitHub
```

## 📝 Estándares de Código

### HTML
- Usa HTML5 semántico
- Mantén la indentación consistente (2 espacios)
- Agrega atributos alt a las imágenes
- Usa clases CSS descriptivas

```html
<!-- Bueno -->
<section class="tip-category">
  <h3 class="category-title">
    <i class="fas fa-calculator"></i>
    Fórmulas Avanzadas
  </h3>
</section>

<!-- Evitar -->
<div class="tc">
  <h3>Fórmulas</h3>
</div>
```

### CSS
- Usa variables CSS para colores y medidas
- Mantén la especificidad baja
- Agrupa propiedades relacionadas
- Usa nombres de clases descriptivos

```css
/* Bueno */
.tip-card {
  background: var(--white);
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
  transition: var(--transition);
}

/* Evitar */
.tc {
  background: #fff;
  border-radius: 8px;
}
```

### JavaScript
- Usa ES6+ cuando sea posible
- Mantén funciones pequeñas y enfocadas
- Agrega comentarios para lógica compleja
- Maneja errores apropiadamente

```javascript
// Bueno
function animateCounter(element, target, duration = 2000) {
  let start = 0;
  const increment = target / (duration / 16);
  
  function updateCounter() {
    start += increment;
    if (start < target) {
      element.textContent = Math.floor(start);
      requestAnimationFrame(updateCounter);
    } else {
      element.textContent = target;
    }
  }
  
  updateCounter();
}

// Evitar
function animate(el, t) {
  // código sin comentarios y nombres poco descriptivos
}
```

## 📊 Agregar Nuevos Tips

### Estructura para Tips de Excel
```html
<div class="tip-card">
  <div class="tip-header">
    <h4>Nombre del Tip</h4>
    <span class="tip-badge">Nivel</span>
  </div>
  <div class="tip-content">
    <!-- Contenido del tip -->
  </div>
</div>
```

### Niveles de Dificultad
- **Básico**: Para usuarios principiantes
- **Intermedio**: Requiere conocimiento previo
- **Avanzado**: Para usuarios experimentados
- **Experto**: Técnicas muy especializadas

### Estructura para Fórmulas
```html
<div class="formula-item">
  <code>=FORMULA(argumentos)</code>
  <p>Descripción clara de qué hace la fórmula</p>
</div>
```

### Estructura para Atajos
```html
<div class="shortcut-item">
  <kbd>Ctrl + Tecla</kbd>
  <span>Descripción de la acción</span>
</div>
```

## 🎨 Guías de Diseño

### Colores
- Usa las variables CSS definidas
- Mantén consistencia con la paleta existente
- Asegura buen contraste para accesibilidad

### Tipografía
- Usa la fuente Inter para consistencia
- Mantén jerarquía clara con tamaños de fuente
- Usa pesos de fuente apropiados

### Espaciado
- Usa las variables de espaciado definidas
- Mantén consistencia en márgenes y padding
- Respeta el grid system existente

## 🧪 Testing

### Antes de Enviar tu PR
- [ ] Prueba en Chrome, Firefox, Safari
- [ ] Verifica responsive design en móvil
- [ ] Valida HTML y CSS
- [ ] Prueba funcionalidades JavaScript
- [ ] Verifica accesibilidad básica

### Herramientas Recomendadas
- [W3C HTML Validator](https://validator.w3.org/)
- [W3C CSS Validator](https://jigsaw.w3.org/css-validator/)
- [WAVE Web Accessibility Evaluator](https://wave.webaim.org/)
- Chrome DevTools para responsive testing

## 📱 Responsive Design

### Breakpoints
```css
/* Móvil */
@media (max-width: 480px) { }

/* Tablet */
@media (max-width: 768px) { }

/* Desktop */
@media (min-width: 769px) { }
```

### Principios
- Mobile-first approach
- Contenido accesible en todos los tamaños
- Navegación intuitiva en móvil
- Imágenes que se adapten

## 🌐 Internacionalización

Si quieres agregar soporte para otros idiomas:
- Crea archivos separados por idioma
- Usa estructura de carpetas clara (`/es/`, `/en/`, etc.)
- Mantén consistencia en navegación
- Considera diferencias culturales

## 📋 Checklist para Pull Requests

- [ ] El código sigue los estándares establecidos
- [ ] Se agregaron comentarios donde es necesario
- [ ] Se probó en múltiples navegadores
- [ ] El diseño es responsive
- [ ] Se actualizó la documentación si es necesario
- [ ] Los commits tienen mensajes descriptivos
- [ ] No hay conflictos con la rama main

## 🏷️ Etiquetas para Issues

- `bug`: Errores en el código
- `enhancement`: Nuevas funcionalidades
- `documentation`: Mejoras en documentación
- `good first issue`: Ideal para nuevos contribuidores
- `help wanted`: Se necesita ayuda de la comunidad
- `question`: Preguntas sobre el proyecto

## 💬 Comunicación

### Canales
- GitHub Issues: Para bugs y features
- GitHub Discussions: Para preguntas generales
- Email: tips@excelpowerbi.com

### Código de Conducta
- Sé respetuoso con otros contribuidores
- Proporciona feedback constructivo
- Ayuda a otros cuando puedas
- Mantén las discusiones enfocadas en el proyecto

## 🎉 Reconocimiento

Los contribuidores serán reconocidos en:
- README.md del proyecto
- Página de créditos en el sitio web
- Releases notes cuando corresponda

## 📚 Recursos Útiles

### Documentación
- [MDN Web Docs](https://developer.mozilla.org/)
- [CSS-Tricks](https://css-tricks.com/)
- [JavaScript.info](https://javascript.info/)

### Herramientas
- [VS Code](https://code.visualstudio.com/)
- [Git](https://git-scm.com/)
- [GitHub Desktop](https://desktop.github.com/)

### Excel y Power BI
- [Microsoft Learn](https://learn.microsoft.com/)
- [Power BI Community](https://community.powerbi.com/)
- [Excel Help Center](https://support.microsoft.com/excel)

---

¡Gracias por contribuir a hacer de este proyecto un mejor recurso para la comunidad de analistas de datos! 🚀