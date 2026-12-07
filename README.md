# 🦷 NovaDent — Landing Page Odontológica

Landing page moderna, responsiva y orientada a la conversión para una clínica dental en el Centro de Lima, Perú. Diseñada con foco en velocidad de carga, accesibilidad y reserva rápida de citas mediante modal interactivo y WhatsApp.

🌐 **Demo en vivo:** [https://dantemvargas.github.io/NovaDent/](https://dantemvargas.github.io/NovaDent/)

![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=000)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=fff)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=fff)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=fff)
![Radix UI](https://img.shields.io/badge/Radix_UI-shadcn%2Fui-161618?logo=radixui&logoColor=fff)
![pnpm](https://img.shields.io/badge/pnpm-12-F69220?logo=pnpm&logoColor=fff)
![GitHub Pages](https://img.shields.io/badge/Deploy-GitHub_Pages-222222?logo=githubpages&logoColor=fff)

---

## 🚀 Tecnologías Utilizadas

| Tecnología | Propósito |
| --- | --- |
| **React 18** | Construcción de la interfaz modular basada en componentes |
| **TypeScript** | Tipado estático para mayor seguridad y mantenibilidad del código |
| **Vite 6** | Bundler y servidor de desarrollo ultrarrápido |
| **Tailwind CSS** | Estilado utility-first, diseño responsivo y animaciones (`tailwindcss-animate`) |
| **Radix UI + shadcn/ui** | Primitivas accesibles (`Dialog`, `Accordion`, `Label`, `Slot`) combinadas con `class-variance-authority`, `clsx` y `tailwind-merge` |
| **Lucide React** | Set de iconos vectoriales ligeros y consistentes |
| **pnpm** | Gestor de paquetes rápido y eficiente en disco |
| **GitHub Actions & Pages** | Integración y despliegue continuo (CI/CD) automático en cada push a `main` |

---

## ✨ Funcionalidades Principales

- **Barra de anuncios y navegación fija (`Navbar`):** Acceso rápido a todas las secciones y botón directo de reserva.
- **Hero y pilares de confianza:** Propuesta de valor clara con indicadores clínicos y llamado a la acción inmediato.
- **Especialidades y promociones:** Catálogo de tratamientos y ofertas destacadas con precios locales.
- **Comparador Antes / Después (`BeforeAfterSlider`):** Slider interactivo para mostrar resultados reales.
- **Equipo de especialistas y testimonios:** Perfiles del staff odontológico y reseñas de pacientes.
- **Preguntas frecuentes (`FaqSection`):** Acordeón accesible construido con `@radix-ui/react-accordion`.
- **Ubicación y contacto (`LocationSection`):** Información de sede, horarios y referencias de llegada.
- **Conversión directa:** Modal interactivo de reserva (`BookingModal` con `@radix-ui/react-dialog`) y botón flotante de WhatsApp (`FloatingWhatsApp`).

---

## 📁 Estructura del Proyecto

```text
├── .github/workflows/
│   └── deploy.yml          # Pipeline CI/CD para GitHub Pages
├── src/
│   ├── components/
│   │   ├── ui/             # Componentes base estilo shadcn/ui (Button, Dialog, Accordion, Card, Badge, Input, Label)
│   │   ├── Hero.tsx
│   │   ├── Specialties.tsx
│   │   ├── Promotions.tsx
│   │   ├── BeforeAfterSlider.tsx
│   │   ├── Specialists.tsx
│   │   ├── Testimonials.tsx
│   │   ├── FaqSection.tsx
│   │   ├── LocationSection.tsx
│   │   ├── BookingModal.tsx
│   │   └── ...
│   ├── lib/utils.ts        # Helper `cn` (clsx + tailwind-merge)
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── index.html
├── tailwind.config.js
├── tsconfig.json
└── vite.config.ts
```

---

## 🛠️ Instalación y Uso Local

### Requisitos previos
- **Node.js** 20+ (recomendado 22)
- **pnpm**

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/DanteMVargas/NovaDent.git
cd NovaDent

# 2. Instalar dependencias
pnpm install

# 3. Iniciar el servidor de desarrollo
pnpm dev
```

La aplicación estará disponible en `http://localhost:5173`.

### Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `pnpm dev` | Inicia el servidor de desarrollo con HMR |
| `pnpm build` | Verifica tipos con `tsc` y genera el bundle de producción en `dist/` |
| `pnpm preview` | Previsualiza localmente el build de producción |

---

## 📦 Despliegue Automático

El proyecto incluye un workflow en `.github/workflows/deploy.yml` que compila y publica automáticamente la aplicación en **GitHub Pages** cada vez que se hace `push` a la rama `main`.
