# Software Design Proposals

Portafolio académico de Ingeniería en Informática, Duoc UC (2024–2025). Reúne una propuesta de aplicación móvil y un informe técnico en inglés sobre un sistema web de inventarios. Los documentos abordan el levantamiento de requerimientos, la definición de funcionalidades, la selección de tecnologías y la planificación de soluciones de software.

## Proyectos

| Proyecto | Asignatura | Año | Entregable |
|---|---|---|---|
| NutriFun | Programación de Aplicaciones Móviles | 2024 | [Propuesta de proyecto](nutrifun/NutriFun_Project_Proposal.docx) |
| MicroStock | Integrated English Practice | 2025 | [Informe técnico en inglés](microstock/MicroStock_Technical_Report.docx) |

## NutriFun — Aplicación móvil de bienestar

Propuesta de una aplicación multiplataforma para gestionar hábitos personales, registrar actividades y facilitar la interacción entre usuarios. El documento define los objetivos del producto, sus requerimientos y cuatro fases de desarrollo.

### Requerimientos funcionales

- Registro, autenticación y gestión de cuentas mediante Firebase.
- Registro de comidas y cálculo de calorías, con integración opcional de una API de información nutricional.
- Registro de actividades físicas y estimación del gasto calórico.
- Seguimiento de periodos de ayuno y notificaciones.
- Foro comunitario con publicaciones, comentarios y moderación básica.
- Gamificación mediante logros, desafíos y recompensas.
- Personalización de temas, avatares y objetivos personales.

### Requerimientos no funcionales

| Categoría | Objetivo de diseño |
|---|---|
| Compatibilidad | Soporte multiplataforma para Android e iOS |
| Usabilidad | Navegación intuitiva y accesibilidad básica |
| Rendimiento | Optimización para dispositivos de gama baja y sincronización de datos |
| Seguridad | Autenticación segura y protección de datos sensibles |
| Escalabilidad | Capacidad de crecimiento de usuarios dentro de los recursos disponibles |

### Tecnologías contempladas

Ionic, Firebase, Open Food Facts API (integración opcional) y Visual Studio Code.

### Plan de desarrollo

| Fase | Actividades propuestas |
|---|---|
| Diseño y planificación | Definición de requerimientos, arquitectura e interfaz |
| Desarrollo | Implementación de módulos e integraciones |
| Pruebas y validación | Evaluación funcional y de usabilidad, correcciones y optimización |
| Lanzamiento y promoción | Publicación prevista en tiendas de aplicaciones y difusión |

**Estado:** propuesta académica de diseño. No se incluye código fuente, APK ni evidencia de despliegue. Las tecnologías y funcionalidades corresponden a lo previsto en el documento, no a una implementación verificada.

[Consultar propuesta original de NutriFun](nutrifun/NutriFun_Project_Proposal.docx)

## MicroStock — Web-Based Inventory Control System for Small Retailers

Informe técnico individual redactado en inglés en octubre de 2025. Presenta una solución web orientada a pequeños comercios y microemprendedores que administran inventarios mediante registros manuales o planillas. Su objetivo es mejorar la visibilidad del stock, el registro de productos y el seguimiento de ventas.

### Arquitectura descrita

```text
Frontend: HTML5 / CSS3 / JavaScript / Bootstrap
                    ↕
Backend: Python / Flask / RESTful API
                    ↕
Database: MySQL
```

El informe contempla GitHub para control de versiones y Visual Studio Code como entorno de desarrollo.

### Funcionalidades documentadas

- Registro y administración de productos mediante operaciones CRUD.
- Seguimiento de ventas y movimientos de stock.
- Alertas de inventario bajo.
- Dashboard y diseño responsivo.
- Validación de entradas y control de transacciones en MySQL.

### Metodología Scrum

El documento describe roles, Product Backlog, Sprint Backlog, incrementos y eventos de Scrum. Identifica a la estudiante como Product Owner del caso y organiza el desarrollo en dos sprints.

| Sprint | Alcance descrito |
|---|---|
| Sprint 1 | Esquema de base de datos, formularios principales y operaciones CRUD |
| Sprint 2 | Alertas, dashboard y diseño responsivo |

### Validación y limitaciones

El informe describe pruebas alfa de CRUD, actualizaciones de stock y alertas, además de pruebas beta de uso simulado por dos comerciantes. Señala un escenario de 300 productos y 90 días de transacciones simuladas. Propone como ampliaciones futuras el escaneo de códigos de barras, autenticación y exportaciones contables.

**Estado:** informe académico de diseño y desarrollo descrito. No se localizaron código fuente, scripts SQL, datasets ni resultados de pruebas independientes que permitan reproducir o verificar la implementación. Los resultados cualitativos y el alcance de pruebas son los declarados en el informe, no métricas comprobadas de una aplicación en funcionamiento. Las referencias bibliográficas se conservan tal como aparecen en el documento y no se han verificado individualmente.

[Consultar informe técnico original de MicroStock](microstock/MicroStock_Technical_Report.docx)

## Competencias abordadas

- Análisis de problemas y levantamiento de requerimientos funcionales y no funcionales.
- Diseño conceptual de aplicaciones móviles y sistemas web.
- Selección de tecnologías y definición de arquitectura frontend, backend y base de datos.
- Planificación del desarrollo y organización del trabajo mediante Scrum.
- Consideraciones de seguridad, rendimiento, usabilidad y escalabilidad.
- Documentación técnica en español e inglés.

## Estructura del repositorio

```text
software-design-proposals/
├── nutrifun/
│   └── NutriFun_Project_Proposal.docx
├── microstock/
│   └── MicroStock_Technical_Report.docx
└── README.md
```

## Alcance del portafolio

Los entregables se conservan con su contenido académico original, exportado de Google Docs a formato Word. Este repositorio reúne documentación de diseño de software; no contiene aplicaciones ejecutables ni instrucciones de instalación. No se ha generado código nuevo para sustituir los archivos originales no localizados.
