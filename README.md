# Plataforma de alabanza

Caso de estudio. El código es privado porque la plataforma guarda datos de las personas del equipo; aquí explico qué construí y cómo.

**En línea:** [cancionesiccap.vercel.app](https://cancionesiccap.vercel.app) · **Rol:** único desarrollador · **Proyecto personal**, desde julio de 2025

## El problema

Un equipo de alabanza necesitaba organizar cada semana qué canciones se interpretan, quién canta, toca o dirige la danza en cada servicio, y tener a mano los audios y recursos para ensayar. Antes eso se coordinaba por mensajes sueltos por WhatsApp.

<!-- Revisa la última frase: cámbiala por cómo se organizaban realmente antes de la plataforma. -->

## Qué hace

- **Roles:** administrador, líder de alabanza, líder de danza, cantante, músico y danza, cada uno con su panel.
- **Repertorio:** canciones con letra, metadatos, audios y videos de danza.
- **Programación:** servicios con sus canciones y responsables asignados.
- **Recursos y biblioteca:** material de alabanza y de danza en un solo lugar.

## Arquitectura

```mermaid
flowchart LR
  U[Navegador] --> APP[Next.js en Vercel: páginas y API]
  APP --> DB[(PostgreSQL con Prisma)]
  U -- subida de audios --> UP[Servicio en Express]
  UP --> R2[(Cloudflare R2)]
  APP -- URL firmadas de lectura --> R2
```

- Next.js (App Router) con TypeScript: páginas y API en un solo proyecto
- NextAuth con contraseñas guardadas con bcrypt y control de acceso por rol en la API
- PostgreSQL con Prisma
- Audios en Cloudflare R2: se suben por un servicio aparte en Express y se reproducen con URL firmadas que vencen en una hora

## Decisiones técnicas

- **Un solo proyecto en Next.js.** Para un equipo pequeño y sin presupuesto, páginas y API en un mismo despliegue son más fáciles de mantener que dos servicios.
- **Audios en Cloudflare R2.** R2 no cobra por la transferencia de salida, y los audios se escuchan cada semana.
- **Acceso por rol.** Cada persona ve y edita solo lo que le corresponde según su función en el equipo.

## Stack

Next.js, TypeScript, Tailwind CSS, NextAuth, Prisma, PostgreSQL, Cloudflare R2, Express, Vercel

## Capturas

<!-- Agrega capturas con datos de prueba, sin nombres ni correos reales del equipo. -->

Vista de canciones asignadas para los próximos servicios

![alt text](image-3.png)

Vista de un servicio y las canciones asignadas

![alt text](image-4.png)

Vista de la sección de recursos para estudiar

![alt text](image-5.png)
