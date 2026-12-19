# ENA Storage

Sistema web y PWA móvil para el control de inventario de herramientas/productos en almacenes con sugerencias de compra y acomodo basadas en IA (Machine Learning) y desplegado en AWS.

Proyecto de la materia Tecnologías emergentes para el desarrollo de soluciones, FCQI-UABC. 
Docente: Adrian Eduardo Adame Arroyo.

# Problemática y objetivo

## Problemática
En muchos almacenes el control de herramientas se hace de forma manual. No se sabe con certeza qué hay disponible, quién tiene cada herramienta ni cuáles se piden más y no alcanzan. Las peticiones que no se pueden atender se pierden, y el acomodo y las compras se deciden sin datos.

## Objetivo
Construir un MVP que permita:

- registrar usuarios
- llevar el inventario y los préstamos de herramientas
- registrar toda petición, incluso cuando la herramienta no está disponible 
- usar Machine Learning sobre el historial de uso para sugerir qué comprar y cómo acomodar el almacén según la temporada

El sistema es genérico: puede aplicarse a cualquier tipo de almacén.

# Funcionalidades principales

## Administrador (web)

- Inicio de sesión con validación de usuario y contraseña.
- Inventario: consultar, agregar, editar y eliminar herramientas, con confirmación antes de cambios críticos.
- Préstamos: ver solicitudes y devoluciones, incluidas las peticiones sin disponibilidad.
- Usuarios: crear, modificar y eliminar usuarios.
- Reportes de uso por temporada, mes y día.
- Sugerencias: compra y stock y acomodo del almacén, calculadas con ML.

## Empleado (PWA móvil)

- Consultar herramientas disponibles y solicitar una.
- Ver sus préstamos y avisar cuando regresa una herramienta.

## Stack tecnológico
| Capa | Tecnología |
|---|---|
| Frontend | React, Vite, vite-plugin-pwa, React Router, Recharts |
| Backend | Django, Django REST Framework, Nginx, Gunicorn |
| Base de datos | MySQL en Amazon RDS |
| Machine Learning | scikit-learn, mlxtend, pandas |
| Nube | AWS: S3, CloudFront, EC2, RDS, VPC |

## Arquitectura del sistema
- Los usuarios entran por CloudFront (HTTPS), que sirve la PWA desde un bucket privado de S3 y reenvía /api/* al servidor.
- La API corre en una instancia EC2 en subred pública, dentro de la VPC, con su grupo de seguridad.
- La base de datos vive en RDS (MySQL) en una subred privada protegida por una Network ACL.
- El módulo de ML corre dentro de la EC2 como tarea en segundo plano. El botón "Calcular" lo inicia, el frontend consulta su estado y los resultados se guardan en RDS.

## Estructura del repositorio
```
ena-storage/
├── docs/            Documentación, diagramas y requerimientos
├── frontend/        Aplicación React (web y PWA)
├── backend/         API Django y módulo de Machine Learning
├── resources/       Imágenes, logos y recursos de diseño
├── tests/           Pruebas
├── .gitignore
└── README.md
```

Enlace al prototipo en Figma: https://www.figma.com/design/kkkjlv42bFGpaNXBlFablE/ENA-Prototipo?node-id=32-388&t=Mtq23mCVDNTHUax9-1

Paleta: #00385A, #D2DBEB, #335E87, #000000. Tipografía: Proxima Nova (respaldo Inter).

Integrantes
- Angel Alonso Espinosa: @angelalonso56
- Nicol Alejandra Canales Pinedo: @nicolcanales-uabc
- Emilio Rodríguez Castañeda: @EmilioRdgz
