# Recomendaciones para el Portfolio de Alan Valencia

## Cambios urgentes (para que el portfolio funcione para búsqueda de empleo)

### 1. Reemplazar los Case Studies actuales
Los proyectos actuales (Paytm Bonds, Ancestra AI, Toniq AI, Shi+ne) son del portfolio original de una diseñadora. Necesitas **tus proyectos reales**.

**Qué necesito de vos para esto:**
- 2-3 proyectos reales que hayas construido (o construidos por tu cuenta)
- Para cada uno: nombre, descripción corta, qué hiciste, qué stack usaste, resultado/impacto
- Si no tienes proyectos personales con métricas, podemos usar proyectos de código abierto o freelance

**Formato sugerido para cada proyecto:**
```
Título: [Nombre del proyecto]
Descripción: [Qué resuelve en 1-2 líneas]
Tu rol: [Qué hiciste específicamente]
Stack: [Tecnologías usadas]
Resultado: [Métrica o resultado concreto si existe]
```

### 2. Actualizar la sección de Skills / Stack
El About Me tiene un stack genérico. Debería reflejar lo que **realmente** sabes y en qué orden de dominio.

**Preguntas pendientes:**
- ¿Qué frameworks de CSS usas? (Tailwind, styled-components, CSS modules, etc.)
- ¿Usas Git/GitHub activamente? (¿tiene sentido mostrar contributions?)
- ¿Tienes experiencia con testing? (Jest, Cypress, etc.)
- ¿Con bases de datos cuáles has trabajado más? (MySQL, PostgreSQL, MongoDB, etc.)
- ¿Has usado cloud services? (AWS, GCP, Azure, Vercel, etc.)

### 3. La página de Arte
La página `/art` es del portfolio de diseño original. Opciones:
- **Eliminarla** si no tienes arte que mostrar
- **Convertirla** en una página de "Side Projects" o "Lab" donde muestres experimentos personales
- **Renombrarla** a algo más relevante para tu perfil

### 4. Los Case Studies individuales
Los archivos en `/src/pages/case-study/` (paytm-bonds.astro, shine.astro, etc.) están vacíos o con contenido de diseño. Necesitan:
- Reemplazar con TUS proyectos
- O eliminar las rutas que no uses

### 5. SEO y Metadata
- Actualizar `og:image` con una imagen tuya o un logo personal
- Añadir `robots.txt` y `sitemap.xml`
- Considerar añadir schema.org structured data para "Person"

### 6. Formulario de contacto
No hay forma de que un reclutador te contacte desde el portfolio. Opciones:
- Añadir sección de contacto con email/LinkedIn
- Usar un servicio como Formspree o Netlify Forms
- Al menos tener links visibles a LinkedIn y GitHub

### 7. Inglés (importante para mercado laboral)
Tu inglés es básico, pero el portfolio está en español. Esto limita tu alcance. Recomendaciones:
- **Mínimo:** Mantener el portfolio en español pero con una sección en inglés para reclutadores internacionales
- **Ideal:** Portfolio bilingüe con toggle de idioma
- **Mientras tanto:** Asegurar que tu LinkedIn esté en inglés para aparecer en búsquedas internacionales

### 8. Cambiar los textos de diseño a desarrollo
Algunos textos del template original todavía hablan de "design":
- `CaseStudies.astro`: Los tags dicen "Product Design", "Design System", etc.
- Los títulos de case studies mencionan diseño
- El footer podría necesitar actualización

### 9. Optimización de rendimiento
- Comprimir imágenes SVG/cover images
- Añadir lazy loading donde no esté
- Considerar añadir analytics básicos (Plausible, Umami)

## Prioridad de ejecución

| Prioridad | Tarea | Estado |
|-----------|-------|--------|
| P0 | Reemplazar case studies con proyectos reales | Pendiente |
| P0 | Añadir formulario de contacto o links visibles | Pendiente |
| P1 | Actualizar stack con tecnologías reales | Pendiente |
| P1 | Decidir qué hacer con la página de Arte | Pendiente |
| P2 | Añadir SEO básico (og:image, robots.txt) | Pendiente |
| P2 | Considerar bilingüismo para mercado internacional | Pendiente |
