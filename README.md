<div align="center">

<img src="./assets/banner.svg" alt="Nakusu" width="100%" />

<br/>

<a href="https://github.com/Nakusuo?tab=repositories">
  <img src="https://img.shields.io/badge/repos-1C1F1C?style=for-the-badge&logo=github&logoColor=C9C2B0&labelColor=1C1F1C" alt="Repositorios"/>
</a>
<a href="https://instagram.com/n4kusu">
  <img src="https://img.shields.io/badge/instagram-1C1F1C?style=for-the-badge&logo=instagram&logoColor=9B4A55&labelColor=1C1F1C" alt="Instagram"/>
</a>
<img src="https://img.shields.io/badge/Lima-Per%C3%BA-1C1F1C?style=for-the-badge&logo=googlemaps&logoColor=A9856B&labelColor=1C1F1C" alt="Lima, Perú"/>

</div>

<img src="./assets/divider.svg" width="100%" alt=""/>

Estudio Ingeniería de Software en Lima y me muevo entre el diseño y el código:
me importa tanto que la arquitectura tenga sentido como que la interfaz se sienta
bien de usar. Trabajo sobre todo en React y TypeScript por delante, Spring Boot y
FastAPI por detrás.

Ahora mismo estoy con **Huecko**, **SafeZone** y **Clínica Biométrica**. Abajo
están los tres, con cómo funcionan por dentro.

<img src="./assets/divider.svg" width="100%" alt=""/>

## Huecko

<a href="https://github.com/Nakusuo/huecko-frontend">
  <img src="./assets/huecko.svg" width="100%" alt="Huecko — heatmap de disponibilidad del grupo"/>
</a>

Coordinar planes entre amigos sin cuarenta mensajes de WhatsApp. Los usuarios
registran su disponibilidad en bloques recurrentes y puntuales, la app cruza
horarios y propone ventanas donde el grupo realmente coincide.

- **Heatmap semanal** de disponibilidad del grupo, con umbral configurable
- **Propuestas con votación**: de dos a cinco ventanas, confirmación, retrasos e imprevistos
- **Importación OCR** de horarios en borrador
- Modo demo sin backend, más un backend stub para desarrollo
- Contrato de API documentado entre el front y Spring Boot

`React` · `TypeScript` · `Vite` · `Spring Boot` · `Java 17` · `PostgreSQL` · `MongoDB` · `FastAPI`

<details>
<summary><b>Arquitectura — tres repos, una sola idea</b></summary>

<br/>

```mermaid
flowchart LR
    U["Grupo<br/>disponibilidad + votos"]:::a --> F["huecko-frontend<br/>React · TypeScript · Vite"]
    F -- "REST + JWT" --> B["huecko-backend<br/>Spring Boot · Java 17"]
    B --> PG[("PostgreSQL<br/>Flyway")]
    B --> MG[("MongoDB<br/>eventos")]
    B -- "X-Huecko-Token<br/>si falla, siguen las reglas" --> IA["huecko-ai-service<br/>FastAPI · Gemini"]
    F -. "modo demo<br/>sin servidor" .-> D["datos simulados"]
    classDef a fill:#5a2430,color:#f1e6e2,stroke:#9B4A55
    classDef default fill:#1C1F1C,color:#C9C2B0,stroke:#7A8F5C
```

- **La IA no es un punto de falla.** El servicio no guarda datos; si Gemini tarda o se cae, el backend sigue con sus reglas.
- **Persistencia híbrida.** Lo relacional en PostgreSQL con migraciones Flyway, los eventos en MongoDB.
- **Tres formas de arrancar el front.** Conectado con proxy de Vite hacia Spring Boot, `dev:stub` contra un backend de mentira y `dev:demo` sin servidor.
- **El admin observa, no gestiona.** Resumen, salud de las bases, fallos y consola en vivo, sin secretos.

</details>

<details>
<summary><b>Vida de un plan — del hueco al imprevisto</b></summary>

<br/>

```mermaid
stateDiagram-v2
    direction LR
    state "Disponibilidad" as D
    state "Propuesta" as P
    state "Votación" as V
    state "Confirmado" as C
    state "Imprevisto" as I
    state "Votación exprés" as VE
    [*] --> D: horario manual u OCR
    D --> P: 2–5 ventanas sobre el umbral
    P --> V
    V --> C: gana una ventana
    C --> I: alguien se cae
    I --> VE: con plazo
    VE --> C: MANTENER
    VE --> P: REAGENDAR
    VE --> [*]: CANCELAR
    C --> [*]: el plan sale
```

La IA lee el motivo de la ausencia, decide si es **crítica** y sugiere `MANTENER`,
`REAGENDAR` o `CANCELAR`, con los hechos del aviso y no con los votos.

</details>

**Repos:** [`huecko-frontend`](https://github.com/Nakusuo/huecko-frontend) · [`huecko-backend`](https://github.com/Nakusuo/huecko-backend) · [`huecko-ai-service`](https://github.com/Nakusuo/huecko-ai-service)

<img src="./assets/divider.svg" width="100%" alt=""/>

## SafeZone

<a href="https://github.com/Nakusuo/SafeZone_Frontend">
  <img src="./assets/safezone.svg" width="100%" alt="SafeZone — botón de pánico con cuenta regresiva"/>
</a>

Plataforma de apoyo a víctimas de violencia. Cuatro roles con cuatro paneles:
administradora, víctima, psicóloga y defensor legal. La arquitectura va por
features para que cada dominio crezca por separado.

- **Botón de pánico** flotante con geolocalización GPS, alternativa manual y diez segundos de cuenta atrás antes del envío automático
- **Panel de alertas en tiempo real** para que las profesionales atiendan y resuelvan casos
- Gestión de denuncias por tipo de violencia
- Modo mock o backend real, conmutable por variable de entorno

`React 18` · `TypeScript` · `Tailwind` · `Spring Boot`

<details>
<summary><b>Así viaja una alerta de pánico</b></summary>

<br/>

```mermaid
sequenceDiagram
    autonumber
    actor V as Víctima
    participant App as SafeZone
    participant API as Spring Boot
    actor P as Profesional
    V->>App: pulsa SOS
    App->>App: GPS o dirección manual<br/>cuenta atrás de 10 s
    App->>API: POST /api/emergency/alerts
    API-->>P: aparece en el panel de alertas
    P->>API: PATCH …/attend
    P->>API: PATCH …/resolve
    API-->>V: caso atendido
```

```text
src/
├── core/       → auth, apiClient, router
├── features/   → admin · auth · victim · psychologist · defender · shared-features
├── shared/     → UI, tipos, utilidades
└── data/       → mockData.json  (VITE_USE_MOCK=true)
```

</details>

**Repo:** [`SafeZone_Frontend`](https://github.com/Nakusuo/SafeZone_Frontend)

<img src="./assets/divider.svg" width="100%" alt=""/>

## Clínica Biométrica

<a href="https://github.com/Nakusuo/Backend-ClinicaBiometrica">
  <img src="./assets/clinica.svg" width="100%" alt="Clínica Biométrica — login facial"/>
</a>

API de telemedicina: pacientes, doctores, citas y expedientes, con autenticación
JWT y un endpoint de login facial. Documentada en Swagger desde el primer commit.
El frontend va en Angular 16 con videollamadas WebRTC.

`Python` · `FastAPI` · `PostgreSQL` · `SQLAlchemy` · `Angular 16` · `WebRTC`

<details>
<summary><b>Mapa de la API</b></summary>

<br/>

```mermaid
flowchart LR
    A["Angular 16<br/>+ WebRTC"] -- "JWT" --> API["FastAPI<br/>Swagger en /docs"]
    A -- "rostro" --> FL["/auth/facial-login"]
    FL --> API
    API --> R1["pacientes"] & R2["doctores"] & R3["citas"] & R4["expedientes"]
    R1 & R2 & R3 & R4 --> DB[("PostgreSQL<br/>SQLAlchemy")]
    WH["webhook /citas"] --> API
    classDef default fill:#1C1F1C,color:#C9C2B0,stroke:#9B4A55
```

</details>

**Repos:** [`Backend-ClinicaBiometrica`](https://github.com/Nakusuo/Backend-ClinicaBiometrica) · [`Frontend-ClinicaBiometrica`](https://github.com/Nakusuo/Frontend-ClinicaBiometrica)

<img src="./assets/divider.svg" width="100%" alt=""/>

## Lo demás

**Universidad y prácticas.** Ejercicios y entregas de curso: `ProyectoMesaDePartes`,
`CHALK`, `Lenguajes_Programacion-Frontend`, `semana14-DWI`, `Semana-11-appMovil`,
`Estrucutra-de-datos---Cafeteria`. No son portafolio, son el registro de cómo voy
aprendiendo.

**Páginas sueltas.** Hechas a mano, sin framework: `4Skate`, `5minutos`, `5555`.

**Fuera del código.** Diseño, ilustración, 3D y edición — Figma, Photoshop,
Illustrator, Krita, Blender y After Effects.

<img src="./assets/divider.svg" width="100%" alt=""/>

## Actividad

<div align="center">
  <img src="./profile-3d-contrib/profile-customize.svg" width="100%" alt="Contribuciones del último año"/>
</div>

**Últimos movimientos**

<!--START_SECTION:activity-->
1. 🚀 Published release [v0.10.0 · Verificación del correo y dos pasos por correo](https://github.com/Nakusuo/huecko-frontend/releases/tag/v0.10.0) in [Nakusuo/huecko-frontend](https://github.com/Nakusuo/huecko-frontend)
2. 🚀 Published release [v0.11.0 · Verificación del correo y dos pasos por correo](https://github.com/Nakusuo/huecko-backend/releases/tag/v0.11.0) in [Nakusuo/huecko-backend](https://github.com/Nakusuo/huecko-backend)
3. 🚀 Published release [v0.10.0 · Verificación en dos pasos y observabilidad](https://github.com/Nakusuo/huecko-backend/releases/tag/v0.10.0) in [Nakusuo/huecko-backend](https://github.com/Nakusuo/huecko-backend)
4. 🚀 Published release [v0.9.0 · Swagger UI](https://github.com/Nakusuo/huecko-backend/releases/tag/v0.9.0) in [Nakusuo/huecko-backend](https://github.com/Nakusuo/huecko-backend)
5. 🚀 Published release [v0.8.1 · Despliegue en Supabase y Render](https://github.com/Nakusuo/huecko-backend/releases/tag/v0.8.1) in [Nakusuo/huecko-backend](https://github.com/Nakusuo/huecko-backend)
<!--END_SECTION:activity-->

<img src="./assets/footer.svg" width="100%" alt=""/>
