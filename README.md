# Websites KDF / LuX

Monorepositorio de sitios de documentación VuePress. Incluye sitios y guías para App Ops, Shizuku y Storage Redirect, con contenido localizado y recursos estáticos.

## Requisitos
- Node.js LTS compatible con VuePress 1.8.x.
- npm.
- Acceso a Internet para instalar dependencias la primera vez.

## Instalación
```bash
npm install
``

## Desarrollo
```bash
npm run appops:dev
npm run shizuku:dev
npm run sr:dev
npm run www:dev
``

## Compilación de sitios
```bash
npm run appops:build
npm run shizuku:build
npm run sr:build
npm run www:build
``
Los artefactos se generan en las carpetas `.vuepress/dist` correspondientes a cada sitio (revisa la salida de VuePress al compilar).

## Estructura
- `appops/`: documentación de App Ops.
- `shizuku/`: introducción, configuración y guías de Shizuku.
- `storage_redirect/`: documentación de Storage Redirect.
- `package.json`: dependencias y scripts raíz.

Este repositorio es un sitio web/documentación, no un proyecto APK Gradle. No uses instrucciones de compilación Android para él.
