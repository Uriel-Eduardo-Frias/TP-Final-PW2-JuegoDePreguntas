<h1 align="center">🎌 Preguntados Anime Quiz</h1>

<p align="center">
  <strong>Aplicación web de trivia estilo Preguntados con temática de anime, dificultad adaptativa, ranking en tiempo real y panel de analíticas.</strong><br>
  Proyecto final grupal desarrollado para <em>Programación Web 2</em> — Tecnicatura en Desarrollo Web (UNLaM).
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/MySQL_(PDO)-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL PDO" />
  <img src="https://img.shields.io/badge/Mustache-374151?style=for-the-badge&logoColor=white" alt="Mustache" />
  <img src="https://img.shields.io/badge/JavaScript_(AJAX)-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="Chart.js" />
  <img src="https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white" alt="Leaflet" />
  <img src="https://img.shields.io/badge/Dompdf-B91C1C?style=for-the-badge&logoColor=white" alt="Dompdf" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

---

## 📸 Vista Previa

> 🚧 *Capturas de pantalla próximamente.*

---

## 👨‍💻 Mi Contribución en el Proyecto

Dentro del desarrollo en equipo, diseñé, implementé y mantuve módulos clave en **backend, frontend y base de datos**:

### 🏆 Sistema de Ranking Mensual e Histórico con AJAX
*Archivos:* `RankingController`, `RankingModel`, `rankingView.mustache`
- Implementación del **ranking mensual** (filtrable por mes y año) y **ranking histórico acumulado**, con paginación de 10 jugadores por página, destacado de podio (**Top 3**) y resaltado del usuario autenticado.
- Desarrollo del endpoint `obtenerRankingAjax` y consumo asíncrono con `fetch` para alternar entre pestañas, períodos y páginas sin recargar la vista.
- Ajuste de la lógica de puntuación para computar correctamente los puntos por partida dentro del ranking, lobby y perfil, acompañado de scripts SQL de carga inicial.

### ✍️ Módulo de Sugerencia de Preguntas
*Archivos:* `SugerirPreguntaController`, `SugerirPreguntaModel`, `sugerirPreguntaView.mustache`
- Desarrollo integral del flujo MVC para que jugadores propongan nuevas preguntas (enunciado, 4 opciones, respuesta correcta, categoría y franquicia).
- Soporte opcional para subida de recursos multimedia (**JPG/PNG/WEBP** y audios **MP3/WAV/OGG**) gestionados en `public/`.
- Validación doble (cliente y servidor): longitud de 10 a 100 caracteres, expresión regular `/^¿.+\?$/u` para garantizar formato interrogativo (`¿...?`), validación de opciones y persistencia en estado **Pendiente** para revisión editorial.
- Control de acceso exclusivo para usuarios con rol jugador (`id_rol = 1`).

### 📄 Exportación de Reportes PDF y Métricas Dinámicas (Admin)
*Archivos:* `AdminController`, `AdminModel`, `PdfHelper`, `reportePdfView.mustache`
- Integración de **Dompdf** (`vendor/dompdf`), creación de `helper/PdfHelper.php` y extensión de `MustacheRender` mediante `renderHtml()` para generar reportes descargables en formato A4.
- Incorporación de gráficos demográficos (usuarios por país, sexo y rango etario) embebidos en el PDF vía **QuickChart**, junto con métricas generales y tabla de balance de preguntas por período (día, semana, mes, año).
- Cálculo dinámico de estadísticas por pregunta (*veces jugada, acertada y tasa de éxito*) desde `historial_respuesta` y creación del dataset `insert_usuarios_estadisticas.sql` para pruebas demográficas y temporales.

### 🔐 Backend de Registro y Seguridad en Persistencia
*Archivos:* `RegistroController`, `RegistroModel`, `MyDatabase`
- Validaciones de registro en servidor: campos obligatorios, año de nacimiento, formato de correo, prevención de duplicados de usuario/email y carga de foto de perfil con nombre único.
- Refactorización de `MyDatabase::execute()` y consultas del modelo hacia **sentencias preparadas PDO** (`prepare`/`execute`) con parámetros nombrados para prevenir inyección SQL.

### 🎨 Control de Roles, Moderación e Identidad Visual
*Archivos:* `header.php`, `EditorController`, `PartidaModel`, vistas
- Incorporación de avatar y nombre de usuario en la barra de navegación superior (`LoginModel` / `LoginController` / `header.php`), rediseño del lobby, logotipo principal y unificación tipográfica (*Russo One, Bangers, Permanent Marker, Roboto*).
- Separación estricta de permisos en el panel de editor (`rol === 2`) y ajuste en la regla de desactivación automática de preguntas reportadas para derivarlas a moderación (*Baja por reportes*).

---

## 🛠️ Stack Tecnológico

| Capa | Tecnologías y Componentes |
| :--- | :--- |
| **Backend** | PHP con arquitectura **MVC propia**, front controller (`index.php`), router personalizado (`helper/Router.php`), contenedor de dependencias (`app/Configuration.php`), autoloader (`helper/Autoloader.php`) y URLs amigables (`.htaccess`). |
| **Base de Datos** | **MySQL** (`preguntados2`) accedida mediante **PDO** (`helper/MyDatabase.php`). |
| **Frontend** | Motor de plantillas **Mustache**, HTML5, CSS3 responsive y JavaScript vanilla (`fetch`, temporizador, reproductor de audio). |
| **Librerías y APIs** | **Mustache** (vistas), **PHPMailer** (validación SMTP), **phpqrcode** (QR de perfil), **Dompdf + QuickChart** (reportes PDF), **Chart.js** (gráficos interactivos) y **Leaflet + OpenStreetMap / Nominatim** (geolocalización). |
| **CI/CD** | Pipeline automático con **GitHub Actions** (`.github/workflows/deploy.yml`) vía FTP (`lftp`). |

---

## 🧩 Módulos del Sistema

1. **Autenticación, Registro y Perfil**
   - Registro con mapa interactivo (**Leaflet**), carga de avatar y activación por token enviado vía SMTP.
   - Login con gestión de sesiones y redirección por rol (*jugador, editor, administrador*).
   - Perfil público/privado (`/perfil/{id}`), edición de datos y contraseña en dos pasos, código QR compartible, mapa de ubicación e historial paginado de partidas.
   - Buscador de jugadores ordenable por usuario, nombre o puntaje mensual.
2. **Motor de Partidas**
   - Selección de una o varias franquicias de anime activas antes de jugar.
   - Partidas de 15 preguntas con temporizador de 12 segundos validado en **cliente y servidor** (control de recarga y concurrencia).
   - **Dificultad adaptativa:** evaluación del nivel del jugador (*inicial, bajo, medio, alto*) y recalibración dinámica de cada pregunta (*fácil, media, difícil*) según el historial global de respuestas.
   - Soporte para preguntas de texto, imagen, silueta, recompensa y audio (servidos desde `partida/recurso` sin exponer rutas internas).
   - Música de lobby configurable, efectos de sonido, animaciones de victoria y reporte de preguntas vía modal AJAX.
3. **Ranking y Comunidad**
   - Salón de la Fama mensual e histórico con paginación AJAX.
   - Envío de preguntas sugeridas por la comunidad para moderación.
4. **Panel de Editor (`rol = 2`)**
   - Aprobación y rechazo de preguntas sugeridas pendientes.
   - ABM completo de preguntas con búsqueda, filtros combinados, paginación y recuperación de ítems dados de baja por reportes.
   - ABM de categorías y animes con validación MIME de imágenes y regla de negocio mínima de **30 preguntas activas** para habilitar un anime.
5. **Panel de Administrador (`rol = 3`)**
   - Dashboard de métricas globales filtrables por día, semana, mes o año.
   - Gráficos demográficos interactivos con **Chart.js** (país, sexo, franja etaria).
   - Tabla paginada, filtrable y ordenable de rendimiento y dificultad por pregunta.
   - Exportación de reporte estadístico completo en PDF.

---

## 📂 Estructura del Proyecto

```text
TP-Final-PW2-JuegoDePreguntas/
├── .github/workflows/   # Pipeline de deploy automático por FTP (GitHub Actions)
├── app/
│   ├── controller/      # Controladores MVC (Partida, Ranking, SugerirPregunta, Admin, Editor, Perfil...)
│   ├── model/           # Modelos y consultas SQL preparadas con PDO
│   ├── sql/             # Esquema de BD, preguntas iniciales y datasets estadísticos
│   ├── view/            # Plantillas .mustache, header.php y footer.php
│   └── Configuration.php
├── config/
│   └── config.ini       # Credenciales de BD y configuración SMTP
├── helper/              # Autoloader, Router, MyDatabase, MustacheRender, PdfHelper, Mailer, Redirect, Request, Log
├── public/              # Assets estáticos (CSS, JS, imágenes, avatares, audios)
├── vendor/              # Dependencias PHP (Mustache, PHPMailer, phpqrcode, Dompdf)
├── .htaccess            # Reescritura de URLs amigables y protección de directorios internos
└── index.php            # Front controller
```

---

## 🚀 Ejecución en Local

1. **Clonar el repositorio** dentro de `htdocs` (XAMPP / Apache con `mod_rewrite` habilitado y extensión `PDO MySQL` activa):
   ```bash
   git clone https://github.com/Uriel-Eduardo-Frias/TP-Final-PW2-JuegoDePreguntas.git Preguntados
   ```
2. **Importar la base de datos:** ejecutar los scripts ubicados en `app/sql/` en MySQL para crear el esquema `preguntados2`, sus tablas y los datos iniciales.
3. **Configurar `config/config.ini`** con tus credenciales locales:
   ```ini
   db_host = localhost
   db_user = root
   db_pass =
   db_name = preguntados2
   db_port = 3306
   smtp_user = tu_correo@gmail.com
   smtp_pass = tu_clave_de_aplicacion
   ```
4. **Abrir en el navegador:** acceder a `http://localhost/Preguntados` (ajustando `RewriteBase` en `.htaccess` si el nombre de la carpeta difiere).

---

## 👥 Equipo — Programación Web 2 (UNLaM)

Proyecto desarrollado de forma colaborativa para el trabajo práctico final de *Programación Web 2*:

- **Uriel Eduardo Frias** — [@Uriel-Eduardo-Frias](https://github.com/Uriel-Eduardo-Frias)
- **Alan Castellanos** — [@Castellanos98Alan](https://github.com/Castellanos98Alan)
- **Brian Arrojas** — [@BrianArrojas](https://github.com/BrianArrojas)
- **AxeGaete** — [@AxeGaete](https://github.com/AxeGaete)
- **Juan-ib21** — [@Juan-ib21](https://github.com/Juan-ib21)
