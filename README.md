<a href="https://portafolio-jairo-sierra.vercel.app">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-oscuro.svg">
    <img alt="Jairo Sierra: Full-stack, Datos e IA y QA. Construir, probar y analizar." src="assets/banner-claro.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://portafolio-jairo-sierra.vercel.app"><img alt="Portafolio" src="https://img.shields.io/badge/Portafolio-ver_proyectos-121417?style=for-the-badge&logo=vercel&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/jairo-andres31-analyst/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Hablemos-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <img alt="Disponible para primer rol junior" src="https://img.shields.io/badge/Disponible-primer_rol_junior-1A7F37?style=for-the-badge">
</p>

### Hola, soy Jairo 👋

**Ingeniero de Sistemas** de la Pontificia Universidad Javeriana (Bogotá), con materias terminadas y a la espera del grado. Desarrollo software de punta a punta: desde el diseño de la base de datos y la API hasta la interfaz, las pruebas automáticas y el despliegue en la nube. Busco mi primer rol como **desarrollador Full-Stack, QA Automation o Analista de Datos**.

**En qué puedo aportar**

- **Desarrollo full-stack:** aplicaciones web con React, Next.js, Angular, FastAPI, Node.js y ASP.NET Core sobre PostgreSQL y SQL Server, con seguridad desde la base de datos, roles y auditoría.
- **Calidad de software:** pruebas automáticas de interfaz, móvil, API, contrato, carga, seguridad y accesibilidad (Playwright, Selenium, Appium, pytest, REST Assured, Postman, Pact, k6, OWASP ZAP, axe) integradas en CI con GitHub Actions.
- **Datos y BI:** procesos ETL con Python, pandas y Apache Airflow, modelos estrella y tableros en Power BI que responden preguntas de negocio.
- **Automatización e IA:** agentes y asistentes con modelos de lenguaje (LangGraph, RAG, MCP, Gemini, Claude), reconocimiento de voz con Whisper y flujos automáticos con n8n y Power Automate.

Me importa que el software funcione bien de verdad: lo pruebo, lo mido y documento lo que encuentro.

Abajo están mis proyectos, de los más importantes a los demás. La etiqueta de color de cada uno (por ejemplo <img src="assets/lineas/q.svg" height="16" alt="Q"> para QA) indica a qué área pertenece.

> 🇬🇧 *English version at the end of the page.*

<br>

## 🚉 Proyectos

<table>
<tr>
<td width="50%" valign="top">
<a href="https://viasoft-co.pages.dev/"><img src="assets/capturas/proyecto-viasoft.webp" alt="Página de inicio de VIASoft-CO" width="100%"></a>
<p><img src="assets/lineas/v.svg" height="22" alt="Línea V"> &nbsp;<b>VIASoft-CO</b> · <i>en uso real</i></p>
<p>CRM para escuelas de conducción de Colombia, que <b>ya usan dos escuelas en su día a día</b>: matrícula, agenda sin cruces, pagos, multas, instructores, vehículos, documentos en PDF y portal del estudiante. Varias escuelas y sedes en la misma base, con permisos por rol y auditoría de cada cambio. En equipo de dos; el código es privado.</p>
<p><sub>React 19 · TypeScript · Node.js · Express 5 · Zod · PostgreSQL · Supabase (RLS) · Vitest · Supertest · Playwright · Cloudflare Pages · Render</sub></p>
<p><a href="https://viasoft-co.pages.dev/">Ver el sitio</a> · <i>repositorio privado</i></p>
</td>
<td width="50%" valign="top">
<a href="https://medix-ia-demo.vercel.app/"><img src="assets/capturas/proyecto-medix.webp" alt="Captura de la demo de Medix" width="100%"></a>
<p><img src="assets/lineas/m.svg" height="22" alt="Línea M"> &nbsp;<b>Medix</b> · <i>trabajo de grado, Mención de Honor</i></p>
<p>Citas médicas por voz con IA: el paciente habla con una app Android, el backend transcribe el audio, entiende qué quiere y reserva contra agendas de IPS simuladas con <b>HL7 FHIR R4</b>. Equipo de cuatro personas.</p>
<p><sub>Kotlin · FastAPI · faster-whisper · BETO · NATS · Supabase · Next.js · Docker · pytest · Locust</sub></p>
<p><a href="https://medix-ia-demo.vercel.app/">Probar la demo</a> · <a href="https://github.com/orgs/G11-Medix/repositories">Repositorios</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://veta-analitica.vercel.app"><img src="assets/capturas/proyecto-veta.webp" alt="Resumen del visor web de Veta" width="100%"></a>
<p><img src="assets/lineas/d.svg" height="22" alt="Línea D"> &nbsp;<b>Veta · Analítica comercial</b> · <i>datos</i></p>
<p>Analítica de punta a punta con datos reales anonimizados de una sala de ventas de piedra en Cartagena: tablero de Power BI de 9 páginas, visor web y un radar de demanda que lee datos públicos del DANE. Encontró, por ejemplo, que 3 asesores concentran el 93,4 % de la venta.</p>
<p><sub>Python · pandas · Apache Airflow · DuckDB · Power BI · Blazor WebAssembly · pytest · GitHub Actions · Vercel</sub></p>
<p><a href="https://veta-analitica.vercel.app">Ver la demo</a> · <a href="https://veta-analitica.vercel.app/powerbi">Tablero Power BI</a> · <a href="https://github.com/Jairo-Andres/veta-analitica-comercial">Código</a></p>
</td>
<td width="50%" valign="top">
<a href="https://catalogo-whatsapp-sandy.vercel.app/"><img src="assets/capturas/proyecto-mitiendaw.webp" alt="Captura de MiTiendaW" width="100%"></a>
<p><img src="assets/lineas/bq.svg" height="22" alt="Línea BQ"> &nbsp;<b>MiTiendaW</b> · <i>full-stack</i></p>
<p>Un emprendimiento crea su catálogo con link propio y recibe los pedidos armados en WhatsApp. Seguridad desde la base de datos: cada tienda solo ve lo suyo (RLS en todas las tablas), con 154 pruebas de base de datos y permisos. Incluye cupones, API pública, webhooks firmados e integración de pagos con Wompi.</p>
<p><sub>Next.js · TypeScript · Supabase · Tailwind · Zod · Zustand · Wompi · Vitest · Playwright + axe · Postman · Docker · GitHub Actions</sub></p>
<p><a href="https://catalogo-whatsapp-sandy.vercel.app/">Abrir MiTiendaW</a> · <a href="https://github.com/Jairo-Andres/catalogo-whatsapp">Código</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://finanzas-whatsapp-ia.onrender.com/demo"><img src="assets/capturas/proyecto-lucas.webp" alt="Captura de Lucas AI" width="100%"></a>
<p><img src="assets/lineas/ia.svg" height="22" alt="Línea IA"> &nbsp;<b>Lucas AI · WhatsApp Finance</b></p>
<p>Bot de WhatsApp para registrar gastos escribiendo como a un amigo: <i>«pagué 45 lucas de taxi»</i>. Entiende notas de voz y fotos de recibos, lleva presupuestos y responde dudas de finanzas citando la fuente.</p>
<p><sub>FastAPI · LangGraph · RAG con pgvector · Gemini · Groq (LLM y Whisper) · WhatsApp Cloud API · MCP · n8n · pytest · Docker · GitHub Actions</sub></p>
<p><a href="https://finanzas-whatsapp-ia.onrender.com/demo">Probar la demo</a> · <a href="https://github.com/Jairo-Andres/Lucas-ai-whatsapp-finance">Código</a></p>
</td>
<td width="50%" valign="top">
<a href="https://jairo-andres.github.io/qa-automation-portfolio/"><img src="assets/capturas/proyecto-qa-automation.webp" alt="Captura del QA Automation Portfolio" width="100%"></a>
<p><img src="assets/lineas/q.svg" height="22" alt="Línea Q"> &nbsp;<b>QA Automation Portfolio</b></p>
<p>Pruebas de web (Playwright, Selenium, Cucumber y Serenity), móvil (Maestro y Appium), API (REST Assured, Postman y Pact), base de datos, rendimiento, seguridad y accesibilidad, en GitHub Actions y con reporte de Allure. Si una prueba de Selenium falla, el pipeline crea el bug en Jira. Encontré y documenté 20 bugs.</p>
<p><sub>Python · Java · Playwright · Selenium · Cucumber · Serenity BDD · Appium · Maestro · REST Assured · Postman · Pact · k6 · OWASP ZAP · axe-core · PostgreSQL · Docker · Allure · Jira</sub></p>
<p><a href="https://jairo-andres.github.io/qa-automation-portfolio/">Reporte de Allure</a> · <a href="https://github.com/Jairo-Andres/qa-automation-portfolio">Código</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://radar-gov-co.vercel.app/"><img src="assets/capturas/proyecto-radar.webp" alt="Captura del Radar .gov.co" width="100%"></a>
<p><img src="assets/lineas/q.svg" height="22" alt="Línea Q"> &nbsp;<b>Radar .gov.co</b> · <i>QA</i></p>
<p>Auditoría semanal y automática de 61 portales públicos colombianos: accesibilidad (WCAG 2.1 AA), móvil y rendimiento, publicada como ranking. Solo tráfico de visitante normal y respetando robots.txt.</p>
<p><sub>Python · Playwright · axe-core · Lighthouse · pytest · GitHub Actions</sub></p>
<p><a href="https://radar-gov-co.vercel.app/">Ver el radar</a> · <a href="https://github.com/Jairo-Andres/radar-gov-co">Código</a></p>
</td>
<td width="50%" valign="top">
<a href="https://datos-abiertos-citas-api.onrender.com/docs"><img src="assets/capturas/proyecto-api.svg" alt="Ejemplo de consulta a la API de oportunidad de citas" width="100%"></a>
<p><img src="assets/lineas/b.svg" height="22" alt="Línea B"> &nbsp;<b>API de oportunidad de citas</b> · <i>backend</i></p>
<p>Un ETL en pandas descarga, limpia y unifica lo que varios hospitales publican en datos.gov.co (más el archivo Clicsalud 2016–2021), y una API REST lo sirve. Alimenta a La sala de espera.</p>
<p><sub>FastAPI · PostgreSQL · Supabase · pandas · Docker · pytest · GitHub Actions · Render</sub></p>
<p><a href="https://datos-abiertos-citas-api.onrender.com/docs">Documentación</a> · <a href="https://github.com/Jairo-Andres/datos-abiertos-citas-api">Código</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://sala-de-espera-bice.vercel.app/"><img src="assets/capturas/proyecto-sala.webp" alt="Captura de La sala de espera" width="100%"></a>
<p><img src="assets/lineas/d.svg" height="22" alt="Línea D"> &nbsp;<b>La sala de espera</b> · <i>datos</i></p>
<p>Dashboard de cuántos días espera un paciente por una cita médica según lo que publica cada hospital, con turnero, relojes y gráficos explorables, sin sacar conclusiones que los datos no sostienen. Una segunda sala muestra los días que reportan Nueva EPS, Salud Total y EPS Sura.</p>
<p><sub>React · Vite · Tailwind CSS · Python · Vitest · pytest · Playwright + axe · GitHub Actions · Vercel</sub></p>
<p><a href="https://sala-de-espera-bice.vercel.app/">Entrar a la sala</a> · <a href="https://github.com/Jairo-Andres/sala-de-espera">Código</a></p>
</td>
<td width="50%" valign="top">
<a href="https://bitajon-demo.vercel.app/"><img src="assets/capturas/proyecto-bitajon.webp" alt="Logo de Bitajón Stellar" width="100%"></a>
<p><img src="assets/lineas/w3.svg" height="22" alt="Línea W3"> &nbsp;<b>Bitajón Stellar</b> · <i>en equipo</i></p>
<p>Donaciones para fundaciones con trazabilidad en Stellar: el dinero queda en custodia en un contrato inteligente y se libera por hitos. Yo construí la aplicación web y su conexión con Supabase.</p>
<p><sub>React · TypeScript · Vite · Stellar SDK · Soroban · Supabase · TanStack Query · Vercel</sub></p>
<p><a href="https://bitajon-demo.vercel.app/">Probar la demo</a> · <a href="https://github.com/Bitajon/bitajon-stellar">Código</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://tamiz-mail-demo.onrender.com"><img src="assets/capturas/proyecto-tamiz.webp" alt="Panel de Tamiz Mail AI con correos inventados" width="100%"></a>
<p><img src="assets/lineas/ia.svg" height="22" alt="Línea IA"> &nbsp;<b>Tamiz Mail AI</b> · <i>IA y automatización</i></p>
<p>Ordena Gmail con reglas e IA: etiqueta, archiva lo que no hace falta ver y deja en la bandeja lo dudoso. Detecta los correos sensibles dentro de Google y oculta los datos personales del resto antes de consultar a la IA. Nunca borra y todo se puede deshacer.</p>
<p><sub>Google Apps Script · FastAPI · PostgreSQL con pgvector · React · Claude · Gemini · scikit-learn · MCP · pytest · Playwright · Docker · GitHub Actions</sub></p>
<p><a href="https://tamiz-mail-demo.onrender.com">Probar la demo</a> · <a href="https://github.com/Jairo-Andres/tamiz-mail-ai">Código</a></p>
</td>
<td width="50%" valign="top">
<a href="https://personapi-dotnet.azurewebsites.net/app/"><img src="assets/capturas/proyecto-personapi.webp" alt="Interfaz en Angular de personapi-dotnet" width="100%"></a>
<p><img src="assets/lineas/b.svg" height="22" alt="Línea B"> &nbsp;<b>personapi-dotnet</b> · <i>full-stack</i></p>
<p>Aplicación completa para gestionar personas, estudios, profesiones y teléfonos: interfaz en Angular, API REST y SQL Server en Azure. Retomé un laboratorio de la universidad como si fuera un proyecto heredado: documenté y corregí sus fallos, lo pasé a .NET 10 y añadí inicio de sesión con roles e historial de cambios.</p>
<p><sub>Angular 22 · TypeScript · C# · ASP.NET Core 10 · Entity Framework Core · SQL Server · SQLite · Swagger · xUnit · Vitest · Playwright + axe · CodeQL · Docker · Azure</sub></p>
<p><a href="https://personapi-dotnet.azurewebsites.net/app/">Probar la demo</a> · <a href="https://github.com/Jairo-Andres/personapi-dotnet">Código</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/capturas/proyecto-aurora.webp" alt="Panel de mercado de Aurora AI Trading en modo de simulación" width="100%">
<p><img src="assets/lineas/ia.svg" height="22" alt="Línea IA"> &nbsp;<b>Aurora AI Trading</b> · <i>IA y backend</i></p>
<p>Plataforma para investigar trading de criptomonedas <b>sin dinero real</b>: Claude propone, un motor de riesgo con reglas fijas decide y todo corre en simulación o en Binance Demo. Los backtests incluyen comisiones, y documenté que las estrategias probadas no superaron a comprar y mantener.</p>
<p><sub>Python · FastAPI · SQLAlchemy · Alembic · WebSockets · pandas · SciPy · Claude · MCP · Next.js · TypeScript · PostgreSQL · pytest · Playwright · Docker · Render</sub></p>
<p><i>Repositorio privado</i></p>
</td>
<td width="50%" valign="top">
<a href="https://radiopolis-prototipo.vercel.app"><img src="assets/capturas/proyecto-radiopolis.webp" alt="Panel de eventos del prototipo para Radiopolis, con datos ficticios" width="100%"></a>
<p><img src="assets/lineas/fs.svg" height="22" alt="Línea FS"> &nbsp;<b>Radiopolis · Gestión de eventos</b> · <i>prueba técnica</i></p>
<p>De la orden de pauta en PDF al evento listo: tareas por área, confirmación de recibido por versión y alertas cuando algo cambia. Entregué el prototipo navegable, los flujos de n8n y el diseño de la solución. Todos los datos son ficticios.</p>
<p><sub>React · Vite · n8n · Python · Vercel</sub></p>
<p><a href="https://radiopolis-prototipo.vercel.app">Probar el prototipo</a> · <a href="https://github.com/Jairo-Andres/radiopolis-prueba">Código</a></p>
</td>
</tr>
</table>

<details>
<summary><b>Cómo funciona Medix por dentro</b></summary>
<br>

```mermaid
flowchart LR
    APP["📱 App Android<br/>Kotlin"] -- "texto / voz" --> AI["🤖 IA conversacional<br/>FastAPI · Whisper"]
    AI --> API["📅 API de citas<br/>FastAPI · Supabase"]
    APP --> API
    ADMIN["🖥️ Portal admin<br/>Next.js"] --> API
    API -- "HL7 FHIR R4" --> IPS["🏥 IPS simulada"]
    REM["🔔 Recordatorios<br/>Node · Twilio · Firebase"] --> APP
```

| Servicio | Qué hace |
|---|---|
| [medix-app](https://github.com/G11-Medix/medix-app) | App Android: registro, citas, consentimiento y asistente por texto o voz |
| [medix-ai-api](https://github.com/G11-Medix/medix-ai-api) | Reconocimiento de voz con Whisper, manejo de la conversación y extracción de datos de la cita |
| [medix-appointments-api](https://github.com/G11-Medix/medix-appointments-api) | API REST de pacientes, citas y catálogos, con auditoría de operaciones |
| [ips-mock-service](https://github.com/G11-Medix/ips-mock-service) | Simula los sistemas de agenda de las IPS con el estándar **HL7 FHIR R4** |
| [portal-admin-medix](https://github.com/G11-Medix/portal-admin-medix) | Portal web para supervisar pacientes, citas e integraciones |
| [medix-reminders-service](https://github.com/G11-Medix/medix-reminders-service) | Recordatorios de citas por SMS y notificaciones push |

Incluye pruebas funcionales con pytest y colecciones de Bruno, **pruebas de carga** y mediciones de latencia del reconocimiento de voz y de precisión de la IA (matriz de confusión).

</details>

#### Más estaciones

| Línea | Proyecto | Qué es |
|:---:|---|---|
| <img src="assets/lineas/h.svg" height="20" alt="H"> | [**ChocoByte**](https://github.com/Segunda-Hackaton-Internacional/Equipo-11-ChocoByte) | Tienda de café y cacao con trazabilidad en Solana. Segunda Hackatón Internacional, equipo de nueve; estuve en gerencia TI |
| <img src="assets/lineas/h.svg" height="20" alt="H"> | [**TuristicApp**](https://github.com/Jairo-Andres/Entrega02_Hackaton) | App Android de turismo con Google Maps y Firebase, de mi primera hackatón |
| <img src="assets/lineas/d.svg" height="20" alt="D"> | [**Semillero de Producción y Logística**](https://github.com/Jairo-Andres/Semillero) | Lógica de programación de la producción y análisis de resultados para apoyar decisiones de planta: app de escritorio en Flutter con reglas de despacho, métricas y diagrama de Gantt. Proyecto en equipo |
| <img src="assets/lineas/b.svg" height="20" alt="B"> | [**PersonApp hexagonal**](https://github.com/Jairo-Andres/Lab2-Servicio-WEB-en-Hexagonal) | Laboratorio de arquitectura hexagonal: un mismo núcleo con API REST y consola, sobre MariaDB o MongoDB. Java, Spring Boot, Swagger y Docker. En pareja |
| <img src="assets/lineas/fs.svg" height="20" alt="FS"> | **Inventario de celulares** · [backend](https://github.com/Jairo-Andres/parcial-web-celulares-backend) · [frontend](https://github.com/Jairo-Andres/parcial-web-celulares-frontend) | Parcial de desarrollo web: API REST en Java con Spring Boot y PostgreSQL, e interfaz en Angular |
| <img src="assets/lineas/fs.svg" height="20" alt="FS"> | **Reservas para eventos** · [backend](https://github.com/Jairo-Andres/Taller2_ArquisoftBack) · [frontend](https://github.com/Jairo-Andres/Taller2_ArquisoftFront) | Taller de Arquitectura de Software: servicio SOAP con contrato WSDL en Node.js y Sequelize, e interfaz en Next.js. En pareja |
| <img src="assets/lineas/x.svg" height="20" alt="+"> | [**Mapa de usuarios disponibles**](https://github.com/Jairo-Andres/Taller3) | App Android en equipo: registro con foto, mapa y lista de personas disponibles en tiempo real. Kotlin, Firebase y Google Maps |

<br>

## 🎮 Juegos

Hechos desde cero para el navegador, con la misma regla que los proyectos: pruebas automáticas, accesibilidad y planes gratis.

<table>
<tr>
<td width="33%" valign="top">
<p><img src="assets/lineas/f.svg" height="22" alt="Línea F"> &nbsp;<b><a href="https://atinele.vercel.app/">Atínele</a></b></p>
<p>La palabra del día, a la colombiana: seis modos diarios (palabra, municipio con mapa del DANE, dicho, categoría, sopa de letras y crucigrama).</p>
<p><sub>TypeScript · Vite · Vitest · Playwright + axe</sub></p>
<p><a href="https://atinele.vercel.app/">Jugar</a> · <a href="https://github.com/Jairo-Andres/atinele">Código</a></p>
</td>
<td width="33%" valign="top">
<p><img src="assets/lineas/g.svg" height="22" alt="Línea G"> &nbsp;<b><a href="https://mina-sin-fondo.vercel.app/">La mina sin fondo</a></b></p>
<p>Excava, vende y baja más hondo: un tycoon, carreras de vagonetas y un modo versus para 2 a 4 jugadores en línea.</p>
<p><sub>TypeScript · Phaser 4 · Supabase Realtime · Vitest + fast-check</sub></p>
<p><a href="https://mina-sin-fondo.vercel.app/">Jugar</a> · <i>repositorio privado</i></p>
</td>
<td width="33%" valign="top">
<p><img src="assets/lineas/3d.svg" height="22" alt="Línea 3D"> &nbsp;<b><a href="https://trailmates-beta.vercel.app/">TrailMates</a></b> <sub>beta</sub></p>
<p>Off-road cooperativo en 3D para hasta 4 jugadores: empujar, remolcar y cruzar juntos valles, montañas y pantanos.</p>
<p><sub>TypeScript · Three.js · Rapier (WASM) · Node + ws · Playwright</sub></p>
<p><a href="https://trailmates-beta.vercel.app/">Probar la beta</a> · <i>repositorio privado</i></p>
</td>
</tr>
</table>

<br>

## 🛠️ Mi stack, por líneas

<img src="assets/lineas/fs.svg" height="22" alt="FS"> &nbsp;**Full-stack**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-E76F00?style=flat-square&logo=openjdk&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![.NET](https://img.shields.io/badge/ASP.NET_Core_10-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Entity Framework Core](https://img.shields.io/badge/Entity_Framework_Core-512BD4?style=flat-square)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Blazor](https://img.shields.io/badge/Blazor_WebAssembly-512BD4?style=flat-square&logo=blazor&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0B1120?style=flat-square&logo=tailwindcss&logoColor=38BDF8)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Phaser](https://img.shields.io/badge/Phaser_4-8A2BE2?style=flat-square)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter_·_Dart-02569B?style=flat-square&logo=flutter&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger_·_OpenAPI-85EA2D?style=flat-square&logo=swagger&logoColor=black)
![WebSockets](https://img.shields.io/badge/WebSockets-2B2B2B?style=flat-square)
![SOAP](https://img.shields.io/badge/SOAP_·_WSDL-0B5CAD?style=flat-square)
![Stellar SDK](https://img.shields.io/badge/Stellar_SDK-000000?style=flat-square&logo=stellar&logoColor=white)

<img src="assets/lineas/d.svg" height="22" alt="D"> &nbsp;**Datos, IA y automatización**

![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Power BI](https://img.shields.io/badge/Power_BI_·_DAX-F2C811?style=flat-square&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![Excel](https://img.shields.io/badge/Excel_avanzado-217346?style=flat-square)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![RAG](https://img.shields.io/badge/RAG_·_pgvector-4169E1?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat-square)
![Transformers](https://img.shields.io/badge/Transformers_(BETO)-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Whisper](https://img.shields.io/badge/faster--whisper-412991?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Power Automate](https://img.shields.io/badge/Power_Automate-0066FF?style=flat-square)
![Google Apps Script](https://img.shields.io/badge/Google_Apps_Script-4285F4?style=flat-square&logo=googleappsscript&logoColor=white)
![WhatsApp Cloud API](https://img.shields.io/badge/WhatsApp_Cloud_API-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-2B2B2B?style=flat-square)

<img src="assets/lineas/q.svg" height="22" alt="Q"> &nbsp;**QA**

![Playwright](https://img.shields.io/badge/Playwright_(POM)-2EAD33?style=flat-square)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Supertest](https://img.shields.io/badge/Supertest-2B2B2B?style=flat-square)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat-square&logo=selenium&logoColor=white)
![Cucumber](https://img.shields.io/badge/Cucumber_·_Gherkin-23D96C?style=flat-square&logo=cucumber&logoColor=white)
![Serenity BDD](https://img.shields.io/badge/Serenity_BDD-2B2B2B?style=flat-square)
![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white)
![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=flat-square)
![Appium](https://img.shields.io/badge/Appium-EE376D?style=flat-square&logo=appium&logoColor=white)
![Maestro](https://img.shields.io/badge/Maestro-2B2B2B?style=flat-square)
![REST Assured](https://img.shields.io/badge/REST_Assured-4B8B3B?style=flat-square)
![Postman](https://img.shields.io/badge/Postman_·_Newman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Bruno](https://img.shields.io/badge/Bruno-F4AA41?style=flat-square&logo=bruno&logoColor=black)
![Pact](https://img.shields.io/badge/Pact-2B2B2B?style=flat-square)
![Locust](https://img.shields.io/badge/Locust-2B2B2B?style=flat-square)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)
![OWASP ZAP](https://img.shields.io/badge/OWASP_ZAP-00549E?style=flat-square&logo=zap&logoColor=white)
![axe-core](https://img.shields.io/badge/axe--core-663399?style=flat-square)
![Lighthouse](https://img.shields.io/badge/Lighthouse-F44B21?style=flat-square&logo=lighthouse&logoColor=white)
![WCAG](https://img.shields.io/badge/WCAG_2.2-005A9C?style=flat-square)
![Allure](https://img.shields.io/badge/Allure_Report-FF6A00?style=flat-square)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)

<img src="assets/lineas/x.svg" height="22" alt="+"> &nbsp;**Nube, DevOps y forma de trabajo**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=githubpages&logoColor=white)
![CodeQL](https://img.shields.io/badge/CodeQL-2B2B2B?style=flat-square)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=flat-square&logo=render&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-F38020?style=flat-square&logo=cloudflarepages&logoColor=white)
![UptimeRobot](https://img.shields.io/badge/UptimeRobot-3BD671?style=flat-square&logo=uptimerobot&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git_con_PR_y_code_review-F05032?style=flat-square&logo=git&logoColor=white)
![Scrum](https://img.shields.io/badge/Scrum_·_Kanban-6DB33F?style=flat-square)

<br>

<details>
<summary><b>🇬🇧 English version</b></summary>
<br>

### Hi, I'm Jairo 👋

**Systems Engineer** from Pontificia Universidad Javeriana (Bogotá, Colombia), with all coursework completed and awaiting graduation. I build software end to end: from database and API design to the interface, automated tests and cloud deployment. I'm looking for my first role as a **Full-Stack Developer, QA Automation Engineer or Data Analyst**.

**What I bring**

- **Full-stack development:** web apps with React, Next.js, Angular, FastAPI, Node.js and ASP.NET Core on PostgreSQL and SQL Server, with database-level security, roles and audit logs.
- **Software quality:** automated UI, mobile, API, contract, load, security and accessibility tests (Playwright, Selenium, Appium, pytest, REST Assured, Postman, Pact, k6, OWASP ZAP, axe) running in CI with GitHub Actions.
- **Data and BI:** ETL pipelines with Python, pandas and Apache Airflow, star schemas and Power BI dashboards that answer business questions.
- **Automation and AI:** LLM agents and assistants (LangGraph, RAG, MCP, Gemini, Claude), speech recognition with Whisper and automated workflows with n8n and Power Automate.

I care about software that really works: I test it, measure it and document what I find.

Each project below has a coloured label with a letter that shows which area it belongs to.

| Line | Project | What it is | Links |
|:---:|---|---|---|
| <img src="assets/lineas/v.svg" height="20" alt="V"> | **VIASoft-CO** | CRM for Colombian driving schools, **used daily by two real schools**: enrollment, conflict-free scheduling, payments, instructors, vehicles, PDF documents and a student portal. Multi-school, role permissions and full audit log. Team of two; private code | [Site](https://viasoft-co.pages.dev/) |
| <img src="assets/lineas/m.svg" height="20" alt="M"> | **Medix** | Voice-based medical appointments with AI: Android app, speech-to-text, intent detection and booking against simulated clinic schedules using HL7 FHIR R4. Capstone project (team of four), awarded an Honorable Mention | [Demo](https://medix-ia-demo.vercel.app/) · [Repos](https://github.com/orgs/G11-Medix/repositories) |
| <img src="assets/lineas/d.svg" height="20" alt="D"> | **Veta · Sales analytics** | End-to-end analytics on real, anonymized sales data: 9-page Power BI dashboard, Blazor web viewer and a demand radar fed by public data (Airflow, DuckDB) | [Demo](https://veta-analitica.vercel.app) · [Code](https://github.com/Jairo-Andres/veta-analitica-comercial) |
| <img src="assets/lineas/bq.svg" height="20" alt="BQ"> | **MiTiendaW** | Online catalogs that send ready-made orders to WhatsApp. Database-level security (RLS on every table) with 154 database and permission tests | [App](https://catalogo-whatsapp-sandy.vercel.app/) · [Code](https://github.com/Jairo-Andres/catalogo-whatsapp) |
| <img src="assets/lineas/ia.svg" height="20" alt="IA"> | **Lucas AI · WhatsApp Finance** | WhatsApp bot to log expenses in plain Colombian Spanish, with voice notes, receipt photos, budgets and sourced answers (LangGraph, RAG, MCP) | [Demo](https://finanzas-whatsapp-ia.onrender.com/demo) · [Code](https://github.com/Jairo-Andres/Lucas-ai-whatsapp-finance) |
| <img src="assets/lineas/ia.svg" height="20" alt="IA"> | **Tamiz Mail AI** | Sorts Gmail with rules and AI while sensitive emails stay inside Google. It never deletes and everything can be undone | [Demo](https://tamiz-mail-demo.onrender.com) · [Code](https://github.com/Jairo-Andres/tamiz-mail-ai) |
| <img src="assets/lineas/q.svg" height="20" alt="Q"> | **QA Automation Portfolio** | Web, mobile, API, database, performance, security and accessibility tests in CI with Allure reports; failing Selenium tests open Jira bugs. 20 bugs documented | [Allure](https://jairo-andres.github.io/qa-automation-portfolio/) · [Code](https://github.com/Jairo-Andres/qa-automation-portfolio) |
| <img src="assets/lineas/q.svg" height="20" alt="Q"> | **Radar .gov.co** | Weekly automated audit of 61 Colombian public websites: accessibility, mobile and performance. Normal visitor traffic only | [Radar](https://radar-gov-co.vercel.app/) · [Code](https://github.com/Jairo-Andres/radar-gov-co) |
| <img src="assets/lineas/b.svg" height="20" alt="B"> | **Appointment wait-time API** | pandas ETL that unifies Colombian open hospital data, served by a FastAPI REST API | [Docs](https://datos-abiertos-citas-api.onrender.com/docs) · [Code](https://github.com/Jairo-Andres/datos-abiertos-citas-api) |
| <img src="assets/lineas/d.svg" height="20" alt="D"> | **La sala de espera** | Dashboard of how many days patients wait for a medical appointment, based on what each hospital publishes, plus the figures reported by three health insurers (EPS) | [Dashboard](https://sala-de-espera-bice.vercel.app/) · [Code](https://github.com/Jairo-Andres/sala-de-espera) |
| <img src="assets/lineas/w3.svg" height="20" alt="W3"> | **Bitajón Stellar** | Traceable donations on the Stellar blockchain, released by milestones. Team project; I built the web app and its Supabase integration | [Demo](https://bitajon-demo.vercel.app/) · [Code](https://github.com/Bitajon/bitajon-stellar) |
| <img src="assets/lineas/b.svg" height="20" alt="B"> | **personapi-dotnet** | Full-stack app with an Angular 22 interface, an ASP.NET Core 10 REST API and SQL Server on Azure. A university lab I picked up again as a legacy project: bugs documented and fixed, role-based sign-in and change history added | [Demo](https://personapi-dotnet.azurewebsites.net/app/) · [Code](https://github.com/Jairo-Andres/personapi-dotnet) |
| <img src="assets/lineas/ia.svg" height="20" alt="IA"> | **Aurora AI Trading** | Crypto trading research platform that uses **no real money**: Claude proposes, a deterministic risk engine decides, and everything runs in simulation or Binance Demo. Backtests include fees, and I documented that the tested strategies did not beat buy and hold | Private code |
| <img src="assets/lineas/fs.svg" height="20" alt="FS"> | **Radiopolis · Event management** | Technical test: from a PDF advertising order to a ready event, with tasks per area, receipt confirmation and change alerts (React, n8n). Fictional data | [Prototype](https://radiopolis-prototipo.vercel.app) · [Code](https://github.com/Jairo-Andres/radiopolis-prueba) |
| <img src="assets/lineas/h.svg" height="20" alt="H"> | **ChocoByte** | Coffee and cocoa store with Solana traceability (hackathon, team of nine; IT management) | [Code](https://github.com/Segunda-Hackaton-Internacional/Equipo-11-ChocoByte) |
| <img src="assets/lineas/h.svg" height="20" alt="H"> | **TuristicApp** | Android tourism app with Google Maps and Firebase (my first hackathon) | [Code](https://github.com/Jairo-Andres/Entrega02_Hackaton) |
| <img src="assets/lineas/d.svg" height="20" alt="D"> | **Production and Logistics research group** | Flutter desktop app that schedules a plant's production: dispatching rules, metrics and Gantt chart. Team project | [Code](https://github.com/Jairo-Andres/Semillero) |
| <img src="assets/lineas/b.svg" height="20" alt="B"> | **University labs** | Hexagonal architecture with Spring Boot, MariaDB and MongoDB; phone inventory with Spring Boot and Angular; SOAP event booking with Node.js and Next.js; real-time Android map with Firebase. All but the inventory were pair or team work | [Hexagonal](https://github.com/Jairo-Andres/Lab2-Servicio-WEB-en-Hexagonal) · [Inventory](https://github.com/Jairo-Andres/parcial-web-celulares-backend) · [Booking](https://github.com/Jairo-Andres/Taller2_ArquisoftBack) · [Map](https://github.com/Jairo-Andres/Taller3) |

**Games**, built from scratch for the browser: <img src="assets/lineas/f.svg" height="18" alt="F"> [Atínele](https://atinele.vercel.app/) (a Colombian daily word game with six modes), <img src="assets/lineas/g.svg" height="18" alt="G"> [La mina sin fondo](https://mina-sin-fondo.vercel.app/) (mining tycoon and 2–4 player online races) and <img src="assets/lineas/3d.svg" height="18" alt="3D"> [TrailMates](https://trailmates-beta.vercel.app/) (co-op 3D off-road, beta).

Let's talk on [LinkedIn](https://www.linkedin.com/in/jairo-andres31-analyst/) · see everything in my [portfolio](https://portafolio-jairo-sierra.vercel.app).

</details>

---

<p align="center">
  📫 Hablemos en <a href="https://www.linkedin.com/in/jairo-andres31-analyst/">LinkedIn</a> · Todo en mi <a href="https://portafolio-jairo-sierra.vercel.app">portafolio</a>
</p>
