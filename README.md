# Medicore - Sistema de Gestión Médica

Plataforma web para la gestión integral de clínicas y consultorios médicos.

## Descripción

Medicore es una aplicación web estática diseñada para presentar y gestionar los servicios de una clínica médica. Incluye navegación, sección hero, catálogo de servicios y formulario de contacto.

## Tecnologías

- HTML5
- CSS3 (Custom Properties, Flexbox, Grid)
- Nginx (servidor web)
- Docker / Docker Compose

## Equipo de Desarrollo

| Desarrollador   | Rol                        |
|-----------------|----------------------------|
| Ana García      | Frontend Lead              |
| Carlos Mendez   | Frontend Developer         |

## Estructura del Proyecto

```
Medicore/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos globales
├── Dockerfile          # Imagen Docker (Nginx)
├── docker-compose.yml  # Orquestación de contenedores
└── README.md           # Documentación técnica
```

## Ejecutar con Docker

### Requisitos
- Docker Desktop instalado y corriendo

### Pasos

```bash
# Clonar el repositorio
git clone <url-del-repositorio>
cd Medicore

# Construir y levantar el contenedor
docker-compose up -d

# Acceder a la aplicación
# http://localhost:8080
```

### Detener el contenedor

```bash
docker-compose down
```

## Flujo de Trabajo Git

Se utilizó la siguiente estrategia de ramas:

- `main` — rama principal estable
- `dev` — rama de integración
- `feature/*` — nuevas funcionalidades
- `fix/*` — corrección de errores
- `docker/*` — configuración de infraestructura

## Historial de Cambios

| Rama                    | Autor         | Descripción                              |
|-------------------------|---------------|------------------------------------------|
| feature/navbar          | Ana García    | Barra de navegación principal            |
| feature/hero-section    | Carlos Mendez | Sección hero con estadísticas            |
| fix/responsive-bug      | Ana García    | Corrección de responsividad móvil        |
| feature/services        | Carlos Mendez | Sección de servicios con tarjetas        |
| feature/contact-form    | Ana García    | Formulario de contacto y footer          |
| fix/color-contrast      | Carlos Mendez | Corrección de contraste en botón enviar  |
| docker/setup            | Ana García    | Configuración Docker y Docker Compose    |
