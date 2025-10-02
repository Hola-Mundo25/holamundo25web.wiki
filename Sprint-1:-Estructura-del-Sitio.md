<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 1: Estructura del Sitio y Contenido del Equipo</h1>
<h2>1. PLANNING</h2>
<h3>Objetivos del Sprint</h3>
<ul>
<li>Implementar la estructura principal de navegación del sitio</li>
<li>Crear y configurar usuarios para cada integrante del equipo</li>
<li>Desarrollar las páginas clave del portfolio</li>
<li>Publicar contenido individual (CV) de cada miembro</li>
<li>Establecer las bases para la navegación del sitio</li>
</ul>
<h3>Duración</h3>
<p><strong>Semana 1</strong> | <strong>Fecha Inicio:</strong> [12/09/25] | <strong>Fecha Fin:</strong> [19/09/25]</p>
<h3>Roles y Responsabilidades</h3>
<ul>
<li><strong>Usuario 1:</strong> Marcos Piza - Gestión de usuarios, menú principal y publicación de cv</li>
<li><strong>Usuario 2:</strong> Lisandro Cisterna - Páginas Inicio, Presentación y publicación de cv</li>
<li><strong>Usuario 3:</strong> Ivo Konstantinow - Página de Contacto, estructura del site y publicación de cv</li>
<li><strong>Usuario 4:</strong> Fernando Cazon - Configuración general, gestión de contenido, publicación de cv</li>
<li><strong>Usuario 5:</strong> Pilar Molina - Publicación de cv</li>
</ul>
<h3>Alcance del Sprint</h3>
<p>✅ Gestión completa de usuarios del equipo<br>
✅ Menú de navegación principal implementado<br>
✅ Páginas core del sitio creadas<br>
✅ CV individuales publicados<br>
✅ Formulario de contacto funcional</p>
<hr>
<h2>2. REVISAR DOCUMENTACIÓN</h2>
<h3>Requisitos Técnicos Verificados</h3>
<ul>
<li>[x] WordPress instalado y funcionando</li>
<li>[x] Tema compatible con estructura de menús</li>
<li>[x] Capacidad para múltiples usuarios administradores</li>
<li>[x] Plugins necesarios: Elementor, Resume Builder, Contact Form 7</li>
</ul>
<h3>Estructura de Menú Planificada</h3>
<pre><code>📋 Menú Principal
├── 🏠 Inicio (Home)
├── 📄 Presentación
├── 👥 Integrantes
│   ├── CV [Marcos Piza]
│   ├── CV [Ivo Konstantinow]
│   └── CV [Pilar Molina]
|   └── CV [Lisandro Cisterna]
|   └── CV [Fernando Cazon]
├── 💻 Tecnologías (preparado para Sprint 2)
├── 💼 Experiencia Laboral (preparado para Sprint 2)
└── 📧 Contacto
</code></pre>
<h3>Páginas a Crear</h3>
<h4>Página "Inicio"</h4>
<ul>
<li><strong>Función:</strong> Redirige siempre al home del sitio</li>
<li><strong>Contenido:</strong> Sección "Quiénes Somos" con presentación</li>
<li><strong>Configuración:</strong> Establecida como página frontal en Ajustes &gt; Lectura</li>
</ul>
<h4>Página "Presentación"</h4>
<ul>
<li><strong>Función:</strong> Portada institucional del sitio</li>
<li><strong>Contenido requerido:</strong>
<ul>
<li>Misión del equipo</li>
<li>Visión del proyecto</li>
<li>Consignas de valoración</li>
<li>Listado de integrantes</li>
</ul>
</li>
</ul>
<h4>Páginas de CV (Individuales)</h4>
<ul>
<li><strong>Cantidad:</strong> 5 páginas (una por integrante)</li>
<li><strong>Autor:</strong> Cada página publicada por su respectivo usuario</li>
<li><strong>Ubicación:</strong> Submenú de "Integrantes"</li>
<li><strong>Formato:</strong> CV profesional completo</li>
</ul>
<h4>Página "Contacto"</h4>
<ul>
<li><strong>Contenido mínimo requerido:</strong>
<ul>
<li>Formulario de contacto funcional</li>
<li>Email de contacto del equipo</li>
<li>Enlaces a redes sociales</li>
<li>Información web adicional</li>
</ul>
</li>
</ul>
<hr>
<h2>3. REGISTRO DE PLANNING EN WIKI</h2>
<h3>Configuración de Usuarios Realizada</h3>

Usuario | Formato | Rol | Estado
-- | -- | -- | --
Marcos Piza | [Mpiza] | Administrador | ✅ Creado
Ivo Konstantinow | [Ikonstantinow] | Administrador | ✅ Creado
Fernando Cazon | [Fcazon] | Administrador | ✅ Creado
Pilar Molina | [Pmolina] | Administrador | ✅ Creado
Lisandro Cisterna | [Lisandro] | Administrador | ✅ Creado


<h3>Menú Principal Configurado</h3>
<p><strong>Nombre del Menú:</strong> Menú Principal<br>
<strong>Ubicación:</strong> Header/Navegación Principal<br>
<strong>Items configurados:</strong> 6 opciones principales</p>
<pre><code>Configuración del Menú:
- Inicio (Página: Inicio)
- Presentación (Página: Presentación)
- Integrantes (Submenú)
  ↳ CV Nombre 1
  ↳ CV Nombre 2
  ↳ CV Nombre 3
  ↳ CV Nombre 4
  ↳ CV Nombre 5
- Tecnologías (Espacio para Sprint 2)
- Experiencia Laboral (Espacio para Sprint 2)
- Contacto (Página: Contacto)
</code></pre>
<h3>Configuración WordPress Ajustada</h3>
<p><strong>Ajustes &gt; Lectura:</strong></p>
<ul>
<li>Página de inicio: "Inicio"</li>
<li>Página de entradas: </li>
</ul>
<p><strong>Ajustes &gt; Enlaces Permanentes:</strong></p>
<ul>
<li>Estructura: </li>
</ul>
<hr>
<h2>4. ISSUES EN KANBAN</h2>
<h3>4.1 Asignar Issues</h3>
<h4>Issue #1: Gestión de Usuarios</h4>
<ul>
<li><strong>Título:</strong> Crear usuarios de administrador para cada integrante</li>
<li><strong>Descripción:</strong> Configurar 3 usuarios administradores siguiendo el formato [pinicial][apellido]</li>
<li><strong>Asignado a:</strong> [Usuario responsable]</li>
<li><strong>Prioridad:</strong> Alta</li>
<li><strong>Estado:</strong> ✅ Completado</li>
</ul>
<h4>Issue #2: Estructura de Menú</h4>
<ul>
<li><strong>Título:</strong> Diseñar e implementar menú de navegación principal</li>
<li><strong>Descripción:</strong> Crear menú con 6 opciones principales incluyendo submenús para Integrantes</li>
<li><strong>Asignado a:</strong> [Usuario responsable]</li>
<li><strong>Prioridad:</strong> Alta</li>
<li><strong>Estado:</strong> ✅ Completado</li>
</ul>
<h4>Issue #3: Página Inicio</h4>
<ul>
<li><strong>Título:</strong> Crear y configurar página de Inicio</li>
<li><strong>Descripción:</strong> Desarrollar página home con sección "Quiénes Somos" y configurarla como página frontal</li>
<li><strong>Asignado a:</strong> [Usuario responsable]</li>
<li><strong>Prioridad:</strong> Alta</li>
<li><strong>Estado:</strong> ✅ Completado</li>
</ul>
<h4>Issue #4: Página Presentación</h4>
<ul>
<li><strong>Título:</strong> Desarrollar página de Presentación institucional</li>
<li><strong>Descripción:</strong> Incluir Misión, Visión, consignas de valoración y listado de integrantes</li>
<li><strong>Asignado a:</strong> [Usuario responsable]</li>
<li><strong>Prioridad:</strong> Alta</li>
<li><strong>Estado:</strong> ✅ Completado</li>
</ul>
<h4>Issue #5: CV Individual - Usuario 1</h4>
<ul>
<li><strong>Título:</strong> Publicar CV personal [Nombre 1]</li>
<li><strong>Descripción:</strong> Crear y publicar página de CV usando usuario propio</li>
<li><strong>Asignado a:</strong> [Nombre 1]</li>
<li><strong>Prioridad:</strong> Media</li>
<li><strong>Estado:</strong> ✅ Completado</li>
</ul>
<h4>Issue #6: CV Individual - Usuario 2</h4>
<ul>
<li><strong>Título:</strong> Publicar CV personal [Nombre 2]</li>
<li><strong>Descripción:</strong> Crear y publicar página de CV usando usuario propio</li>
<li><strong>Asignado a:</strong> [Nombre 2]</li>
<li><strong>Prioridad:</strong> Media</li>
<li><strong>Estado:</strong> ✅ Completado</li>
</ul>
<h4>Issue #7: CV Individual - Usuario 3</h4>
<ul>
<li><strong>Título:</strong> Publicar CV personal [Nombre 3]</li>
<li><strong>Descripción:</strong> Crear y publicar página de CV usando usuario propio</li>
<li><strong>Asignado a:</strong> [Nombre 3]</li>
<li><strong>Prioridad:</strong> Media</li>
<li><strong>Estado:</strong> ✅ Completado</li>
</ul>
<h4>Issue #8: Página de Contacto</h4>
<ul>
<li><strong>Título:</strong> Implementar página de Contacto</li>
<li><strong>Descripción:</strong> Crear página con formulario, email, redes sociales e info web</li>
<li><strong>Asignado a:</strong> [Usuario responsable]</li>
<li><strong>Prioridad:</strong> Alta</li>
<li><strong>Estado:</strong> ✅ Completado</li>
</ul>
<h3>4.2 Gestionar Issues en Kanban</h3>
<h4>Columnas del Kanban</h4>
<p><strong>📋 Backlog</strong></p>
<ul>
<li>[Vacío - todos los issues fueron procesados]</li>
</ul>
<p><strong>🔄 En Progreso</strong></p>
<ul>
<li>[Vacío - todos los issues completados]</li>
</ul>
<p><strong>✅ Completado</strong></p>
<ul>
<li>Issue #1: Gestión de Usuarios</li>
<li>Issue #2: Estructura de Menú</li>
<li>Issue #3: Página Inicio</li>
<li>Issue #4: Página Presentación</li>
<li>Issue #5: CV Individual - Usuario 1</li>
<li>Issue #6: CV Individual - Usuario 2</li>
<li>Issue #7: CV Individual - Usuario 3</li>
<li>Issue #8: CV Individual - Usuario 4</li>
<li>Issue #9: CV Individual - Usuario 5</li>
<li>Issue #10: Página de Contacto</li>
</ul>
<hr>
<h2>Evidencias Requeridas</h2>
<h3>Capturas Necesarias (cada integrante)</h3>
<ol>
<li><strong>Panel de Usuarios WordPress</strong>
<ul>
<li>Listado de usuarios creados con rol de administrador</li>
</ul>
</li>
<li><strong>Configuración de Menú</strong>
<ul>
<li>https://drive.google.com/drive/u/0/folders/1ZbOh0po2KCOp_kxjSQrDoM8QXvcutq64</li>
</ul>
</li>
<li><strong>Página Inicio</strong>
<ul>
<li>https://drive.google.com/drive/u/0/folders/1ZbOh0po2KCOp_kxjSQrDoM8QXvcutq64</li>
</ul>
</li>
<li><strong>Página Presentación</strong>
<ul>
<li>https://drive.google.com/drive/u/0/folders/1ZbOh0po2KCOp_kxjSQrDoM8QXvcutq64</li>
</ul>
</li>
<li><strong>CV Personal</strong>
<ul>
<li>Cada integrante debe capturar su propia página de CV publicada</li>
<li>https://drive.google.com/drive/u/0/folders/1ZbOh0po2KCOp_kxjSQrDoM8QXvcutq64</li>
</ul>
</li>
<li><strong>Tecnologías</strong>
<ul>
<li>Expresar y detallar cada tecnología utilizada por el equipo (Mayor detalle en Sprint 2)</li>
<li>https://drive.google.com/drive/u/0/folders/1ZbOh0po2KCOp_kxjSQrDoM8QXvcutq64</li>
</ul>
</li>
<li><strong>Nuestros proyectos</strong>
<ul>
<li>https://drive.google.com/drive/u/0/folders/1ZbOh0po2KCOp_kxjSQrDoM8QXvcutq64</li>
</ul>
</li>
<li><strong>Página de Contacto</strong>
<ul>
<li>https://drive.google.com/drive/u/0/folders/1ZbOh0po2KCOp_kxjSQrDoM8QXvcutq64</li>
</ul>
</li>
</ol>
<p><strong>📁 Almacenamiento:</strong> Las capturas se subirán a Drive y se vinculará el documento en esta WIKI.</p>
<hr>
<h2>Checklist de Validación</h2>
<ul>
<li>[x] Todos los integrantes tienen usuario de administrador creado</li>
<li>[x] Menú principal está visible en el sitio público</li>
<li>[x] Página Inicio configurada como home y funcional</li>
<li>[x] Página Presentación incluye Misión y Visión</li>
<li>[x] Los 5 CV están publicados por sus respectivos autores</li>
<li>[x] Página de Contacto tiene al menos 3 formas de contacto</li>
<li>[x] Submenú "Integrantes" contiene los 5 CV</li>
<li>[x] Navegación del sitio es intuitiva y funcional</li>
</ul>
<hr>
<h2>Notas del Sprint 1</h2>
<ul>
<li>✅ Todos los usuarios creados tienen privilegios de administrador</li>
<li>✅ Cada CV fue publicado por su respectivo autor para validación</li>
<li>⚠️ Las secciones "Tecnologías" y "Experiencia Laboral" están en el menú pero sin contenido (preparadas para Sprint 2)</li>
<li>📌 El formulario de contacto requiere plugin instalado (Contact Form 7, WPForms, etc.)</li>
<li>📌 Verificar que los permalinks estén configurados correctamente</li>
</ul>
<hr>
<h2>Enlaces Importantes</h2>
<ul>
<li><strong>Repositorio del Proyecto:</strong> https://github.com/Hola-Mundo25/holamundo25web</li>
<li><strong>Documentación de Capturas:</strong> https://drive.google.com/drive/folders/1HWUTEAYEACHWklDIPeyT_wg24S00z0Pt?usp=sharing</li>
<li><strong>Sitio en Producción:</strong> https://hola-mundo25.page.gd/</li>
</ul>
<hr>
<h2>Retrospectiva</h2>
<h3>¿Qué funcionó bien?</h3>
<ul>
<li>[A completar por el equipo]</li>
</ul>
<h3>¿Qué podemos mejorar?</h3>
<ul>
<li>[A completar por el equipo]</li>
</ul>
<h3>Lecciones Aprendidas</h3>
<ul>
<li>[A completar por el equipo]</li>
</ul>
<hr>
<p><strong>📅 Última Actualización:</strong> [19/09/25]<br>
<strong>📊 Estado:</strong> Sprint 1 Completado<br>
<strong>➡️ Siguiente Sprint:</strong> Sprint 2 - Contenido Técnico y Finalización</p></body></html><!--EndFragment-->
</body>
</html>