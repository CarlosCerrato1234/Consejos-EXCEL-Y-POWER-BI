# Guía de Despliegue en GitHub Pages

Esta guía te ayudará a desplegar la página web de Tips de Excel y Power BI en GitHub Pages de forma gratuita.

## 🚀 Pasos para Desplegar

### 1. Crear Repositorio en GitHub

1. Ve a [GitHub](https://github.com) e inicia sesión
2. Haz clic en "New repository" (Nuevo repositorio)
3. Nombra tu repositorio (ej: `tips-excel-power-bi`)
4. Marca como "Public" para usar GitHub Pages gratis
5. Haz clic en "Create repository"

### 2. Subir Archivos al Repositorio

#### Opción A: Usando GitHub Web Interface
1. En tu repositorio recién creado, haz clic en "uploading an existing file"
2. Arrastra todos los archivos del proyecto a la zona de subida
3. Escribe un mensaje de commit: "Initial commit - Excel & Power BI Tips website"
4. Haz clic en "Commit changes"

#### Opción B: Usando Git (Línea de Comandos)
```bash
# Clona tu repositorio
git clone https://github.com/tu-usuario/tips-excel-power-bi.git
cd tips-excel-power-bi

# Copia todos los archivos del proyecto a esta carpeta

# Agrega todos los archivos
git add .

# Commit inicial
git commit -m "Initial commit - Excel & Power BI Tips website"

# Sube los archivos
git push origin main
```

### 3. Activar GitHub Pages

1. Ve a tu repositorio en GitHub
2. Haz clic en "Settings" (Configuración)
3. Desplázate hacia abajo hasta la sección "Pages"
4. En "Source", selecciona "Deploy from a branch"
5. Selecciona "main" como branch
6. Selecciona "/ (root)" como folder
7. Haz clic en "Save"

### 4. Acceder a tu Sitio Web

- Tu sitio estará disponible en: `https://tu-usuario.github.io/tips-excel-power-bi`
- GitHub puede tardar unos minutos en procesar y desplegar el sitio
- Recibirás una notificación cuando esté listo

## 🔧 Configuración Avanzada

### Dominio Personalizado (Opcional)

Si tienes un dominio propio:

1. En la sección "Pages" de Settings
2. En "Custom domain", ingresa tu dominio (ej: `tips.tudominio.com`)
3. Marca "Enforce HTTPS"
4. Configura los DNS de tu dominio:
   ```
   CNAME record: tips -> tu-usuario.github.io
   ```

### Variables de Entorno

Para configuraciones específicas, edita `_config.yml`:

```yaml
# Cambia estos valores por los tuyos
url: "https://tu-usuario.github.io"
baseurl: "/tips-excel-power-bi"
github_username: tu-usuario
```

## 📊 Analytics y Monitoreo

### Google Analytics (Opcional)

1. Crea una cuenta en [Google Analytics](https://analytics.google.com)
2. Obtén tu tracking ID (ej: `UA-XXXXXXXX-X`)
3. Edita `_config.yml` y descomenta:
   ```yaml
   google_analytics: UA-XXXXXXXX-X
   ```

### Google Search Console

1. Ve a [Google Search Console](https://search.google.com/search-console)
2. Agrega tu sitio web
3. Verifica la propiedad usando el método HTML tag
4. Envía tu sitemap: `https://tu-usuario.github.io/tips-excel-power-bi/sitemap.xml`

## 🔄 Actualizaciones Automáticas

### Workflow de GitHub Actions (Opcional)

Crea `.github/workflows/deploy.yml` para automatizar el despliegue:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    
    - name: Setup Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '16'
    
    - name: Install dependencies
      run: npm install
    
    - name: Build
      run: npm run build
    
    - name: Deploy
      uses: peaceiris/actions-gh-pages@v3
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./dist
```

## 🛠️ Solución de Problemas

### Problema: El sitio no se carga
**Solución:**
- Verifica que `index.html` esté en la raíz del repositorio
- Asegúrate de que GitHub Pages esté activado
- Espera unos minutos para que se procese

### Problema: CSS/JS no se cargan
**Solución:**
- Verifica las rutas en `index.html`
- Asegúrate de que los archivos CSS y JS estén en las carpetas correctas
- Revisa la consola del navegador para errores

### Problema: Imágenes no se muestran
**Solución:**
- Verifica que las URLs de las imágenes sean correctas
- Asegúrate de que las imágenes externas permitan hotlinking
- Considera subir imágenes importantes al repositorio

### Problema: Formulario de contacto no funciona
**Solución:**
- GitHub Pages es estático, no puede procesar formularios
- Usa servicios como Formspree, Netlify Forms, o EmailJS
- Ejemplo con Formspree:
  ```html
  <form action="https://formspree.io/f/tu-form-id" method="POST">
  ```

## 📈 Optimización

### Performance
- Comprime imágenes antes de subirlas
- Minifica CSS y JavaScript para producción
- Usa CDN para librerías externas

### SEO
- Asegúrate de que todos los meta tags estén configurados
- Crea un archivo `robots.txt`:
  ```
  User-agent: *
  Allow: /
  Sitemap: https://tu-usuario.github.io/tips-excel-power-bi/sitemap.xml
  ```

### Accesibilidad
- Verifica contraste de colores
- Asegúrate de que la navegación funcione con teclado
- Agrega texto alternativo a todas las imágenes

## 🔒 Seguridad

### HTTPS
- GitHub Pages incluye HTTPS automáticamente
- Siempre marca "Enforce HTTPS" en la configuración

### Content Security Policy
Agrega headers de seguridad en `_headers` (si usas Netlify) o en el HTML:
```html
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src https://fonts.gstatic.com;">
```

## 📱 Testing

### Antes del Despliegue
- [ ] Prueba en múltiples navegadores
- [ ] Verifica responsive design
- [ ] Valida HTML y CSS
- [ ] Prueba velocidad de carga
- [ ] Verifica accesibilidad

### Herramientas de Testing
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [GTmetrix](https://gtmetrix.com/)
- [WAVE Web Accessibility Evaluator](https://wave.webaim.org/)

## 🎯 Próximos Pasos

Después del despliegue:

1. **Promoción:**
   - Comparte en redes sociales
   - Envía a comunidades relevantes
   - Considera crear contenido en blog

2. **Mantenimiento:**
   - Actualiza contenido regularmente
   - Monitorea analytics
   - Responde a feedback de usuarios

3. **Expansión:**
   - Agrega más tips y recursos
   - Considera agregar un blog
   - Implementa funcionalidades avanzadas

## 📞 Soporte

Si tienes problemas con el despliegue:
- Revisa la [documentación oficial de GitHub Pages](https://docs.github.com/en/pages)
- Busca en [GitHub Community](https://github.community/)
- Abre un issue en el repositorio del proyecto

---

¡Tu sitio web de Tips de Excel y Power BI estará en línea y disponible para ayudar a la comunidad de analistas de datos! 🚀