# MVTechwave React Website

Responsive multi-page company website built with React, Vite, React Router and Lucide icons.

## Requirements
- Node.js 18+ (Node.js 20 LTS recommended)
- npm

## Run locally
```bash
npm install
npm run dev
```
Open the localhost URL shown by Vite.

## Production build
```bash
npm run build
npm run preview
```
The production output is created in `dist/`.

## Pages
Home, About, Services, Projects, Technology, Careers and Contact.

## Before publishing
- Confirm/update company email and phone number in `src/App.jsx`.
- Replace illustrative project/building photos with approved company images.
- Contact form currently validates and displays an on-page notice; it does not send or store messages. Connect it to an email service or backend before production.
- Add your real project case studies and company details.


## Official logo
The supplied MVTechwave logo is included at `src/assets/logo.webp` and displayed in the site header and footer. To replace it later, overwrite that image while keeping the same filename.
