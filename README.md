# Lectivo · Web

Frontend de **Lectivo**, el generador automático de horarios para colegios de primaria (LOMLOE Madrid).
La API, el motor de generación y la base de datos están en [GeneradorHorarios-be](https://github.com/jesusprodriguezUnir/GeneradorHorarios-be).

## Stack

| Pieza | Tecnología |
|---|---|
| Framework | Angular 21 · zoneless (`provideZonelessChangeDetection`) · signals |
| UI | PrimeNG 21 |
| Tiempo real | `@microsoft/signalr` para seguir el progreso de la generación |
| PWA | `@angular/service-worker` |
| E2E | Playwright |
| Despliegue | Vercel (SPA con rewrite a `index.html`) |

## Arranque

Requiere la API levantada en `http://localhost:5000` (ver el README del backend).

```bash
npm install
npm start          # http://localhost:4200
```

La URL de la API se configura en `src/environments/`: `http://localhost:5000/api` en desarrollo y `/api` en producción.

## Estructura

```
src/app/
├── core/        # auth (guards, sesión demo) y cliente de la API
├── shell/       # layout y navegación
├── shared/      # componentes de UI y la rejilla de horario reutilizable
└── features/    # login, dashboard, config, generator, schedule-result,
                 # my-schedule, teacher-profile
```

Cada feature es autocontenida y se carga por ruta.

## Flujo de la demo

1. Entra como **jefatura de estudios** y revisa el panel del colegio demo.
2. En **Generador**, recorre los cuatro pasos y pulsa **Generar horario**: el progreso llega por SignalR.
3. Revisa conflictos, edita una celda y **publica** el horario.
4. Cambia a un perfil de **profesor**: en **Mi horario** aparece el horario publicado, también en vista móvil.

## Tests

```bash
npm run e2e        # Playwright
npm run e2e:ui     # Playwright en modo interactivo
```

Los escenarios E2E cubren login, guards de autorización, generador y resultado (`e2e/`).
