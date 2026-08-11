# SpectraVision — spectravisionwebapi

Frontend web del sistema de gestión para el consultorio óptico **SpectraVision**. Es una aplicación **Spring Boot + Thymeleaf** que consume la API REST del backend ([`SpectraVision_Pisip`](../SpectraVision_Pisip)) y ofrece la interfaz que usa el personal del consultorio para gestionar clientes, historias clínicas, exámenes visuales, citas, certificados, entregas y seguimientos.

> Este repositorio **no tiene base de datos propia ni lógica de negocio real** — todo el dominio vive en el backend. Este proyecto solo renderiza pantallas y llama a la API vía `WebClient`.

## Arquitectura

```
┌─────────────────────────┐        REST (WebClient)        ┌──────────────────────────┐
│   spectravisionwebapi    │ ──────────────────────────────▶ │   SpectraVision_Pisip     │
│   Thymeleaf · puerto 8081│ ◀────────────────────────────── │   API REST · puerto 8080  │
└─────────────────────────┘                                  └──────────────┬───────────┘
                                                                             │ JPA
                                                                     ┌───────▼────────┐
                                                                     │  PostgreSQL     │
                                                                     │  spectraVision  │
                                                                     └───────┬────────┘
                                                                             │
                                                                     ┌───────▼────────┐
                                                                     │  Twilio (WhatsApp) │
                                                                     └────────────────┘
```

Los dos proyectos se ejecutan por separado y deben estar corriendo **al mismo tiempo** para que la app funcione.

## Stack técnico

- **Java 17** · **Spring Boot 4.1**
- Thymeleaf + [thymeleaf-layout-dialect](https://github.com/ultraq/thymeleaf-layout-dialect)
- Spring WebFlux `WebClient` (cliente HTTP hacia el backend)
- Sesión HTTP (`HttpSession`) para login, con interceptor de rutas por rol
- [openhtmltopdf](https://github.com/danfickle/openhtmltopdf) para generar PDFs (certificados y exámenes visuales)
- Tema admin basado en Bootstrap (Material Design Icons, Select2, SweetAlert2)
- Lombok

## Requisitos previos

- JDK 17+
- El backend [`SpectraVision_Pisip`](../SpectraVision_Pisip) corriendo en `localhost:8080` (con su propia base de datos PostgreSQL ya migrada/levantada — ver el README de ese repo)

## Cómo correrlo

```bash
./mvnw spring-boot:run
```

La app queda disponible en `http://localhost:8081`. Necesita el backend arriba en el puerto 8080 (configurado en `WebClientConfig`, base URL `http://localhost:8080/api/spectra`).

## Módulos

| Módulo | Descripción |
|---|---|
| **Clientes** | Registro, edición, listado y baja lógica (con cascada a historia clínica, citas y entregas asociadas) |
| **Historias Clínicas** | Una por cliente, con antecedentes y observaciones generales |
| **Exámenes Visuales** | Agudeza visual, esfera/cilindro/eje por ojo, recomendaciones, diagnóstico — con descarga en PDF |
| **Citas** | Agendar, reprogramar, cancelar; valida choques de horario; envía confirmación por WhatsApp |
| **Certificados** | Se generan a partir de un examen visual; descarga en PDF |
| **Entregas** | Registro de entrega de lentes; envía aviso por WhatsApp cuando están listos |
| **Seguimientos** | Seguimiento posterior a una entrega, con página de **Alertas** de seguimientos próximos a vencer |
| **Usuarios / Roles** | Gestión de usuarios y asignación de roles; login con contraseña hasheada (BCrypt, en el backend); rutas de administración protegidas por rol |

## Notificaciones por WhatsApp

La confirmación de citas y el aviso de entrega de lentes se envían por WhatsApp usando **Twilio**. Esa integración vive enteramente en el backend (`SpectraVision_Pisip`) — este repositorio no tiene ninguna dependencia de Twilio. Para las respuestas del cliente (confirmar/cancelar una cita) hace falta exponer el backend con un túnel (ngrok en desarrollo) y configurar el webhook en la consola de Twilio; ver el README del backend para el detalle.

## Estructura del proyecto

```
src/main/java/.../
├── controller/      Controladores Thymeleaf (uno por módulo)
├── service/         Clientes HTTP hacia la API (WebClient)
│   └── impl/
├── model/
│   ├── request/     DTOs que se envían al backend
│   └── response/    DTOs que se reciben del backend
└── configuration/   WebClient, interceptor de sesión, MVC

src/main/resources/
├── templates/       Vistas Thymeleaf, una carpeta por módulo
│   └── layout/       Layout base (sidebar, navbar, tema, SweetAlert)
└── static/          Tema admin (CSS/JS/vendors), assets
```

## Notas de desarrollo

- El login guarda `idUsuario`, `usuario`, `nombreCompleto` y `roles` en la sesión; `SesionInterceptor` protege todas las rutas salvo `/login`, `/logout`, `/assets/**` y `/error`, y restringe `/usuario`, `/rol` y `/usuariorol` al rol de administrador.
- Hay una hoja de estilos alterna (`assets/css/light-preview.css`) para previsualizar la app en tema claro — se activa/desactiva comentando su `<link>` en `layout.html`.
- La barra de búsqueda del navbar filtra en vivo las tablas de las páginas de listado (por nombre/cédula donde aplica).
