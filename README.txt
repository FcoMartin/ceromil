PROYECTO: Entorno de pruebas Server-Side GTM (sGTM)
=====================================================

OBJETIVO
--------
Página web mínima para practicar la implementación de Google Tag
Manager server-side (sGTM), como preparación técnica para un proceso
de selección (Digital Analytics Implementation Specialist).

No es un proyecto de producción. Es un entorno controlado para
validar conceptos: contenedor web -> contenedor servidor -> GA4 /
Google Ads / Meta CAPI.

ALCANCE DE LAS PRUEBAS
-----------------------
- Contenedor GTM web con tag "Google Tag" (GA4) apuntando a
  server_container_url.
- Contenedor GTM servidor desplegado en Google Cloud Run.
- Validación de payloads con GA4 Event Builder
  (https://ga-dev-tools.google/ga4/event-builder/).
- Envío de hits de Measurement Protocol directamente al servidor
  (path correcto: /g/collect, no /mp/collect).
- Verificación en GTM Preview/Debug mode del contenedor servidor.
- Pendiente: Consent Mode v2 y tags de conversión server-side de
  Meta CAPI / Google Ads Enhanced Conversions.

INFRAESTRUCTURA
----------------
- Hosting del sitio de pruebas: por decidir entre GitHub Pages,
  Netlify o Vercel (los tres válidos; se usará dominio propio
  .com, no el subdominio gratuito del proveedor, para evitar
  problemas de cookies de primera parte).
- Servidor sGTM: Google Cloud Run (aprovisionamiento automático),
  URL tipo *.run.app.
- Contenedor GTM servidor: Client GA4 + Tag GA4 server-side.

NOTAS TÉCNICAS RELEVANTES
--------------------------
- El servidor sGTM en *.run.app solo permite cookies de
  JavaScript, no HttpOnly de primera parte reales. Para eso hace
  falta mapear un dominio propio (mismo dominio que el sitio).
- Paths válidos que reclama el Client GA4 en el contenedor
  servidor: /collect, /g/collect, /j/collect.
- Las pruebas con curl/PowerShell dan error CORS si se lanzan
  desde la consola de un dominio ajeno (ej. ga-dev-tools.google);
  hay que probarlas desde el propio sitio o vía terminal (curl.exe,
  no el alias de Invoke-WebRequest).

RECURSOS DE REFERENCIA
------------------------
- Documentación oficial: developers.google.com/tag-platform/tag-manager/server-side
- Simo Ahava (blog): simoahava.com
- Stape Academy (formación gratuita sGTM): academy.stape.io
- GA4 Event Builder: ga-dev-tools.google/ga4/event-builder/

ESTADO ACTUAL
--------------
En construcción. Próximo paso: montar la página de pruebas en
hosting con dominio propio y repetir el envío del evento de test
contra el path /g/collect para confirmar que aparece en el Preview
del contenedor servidor.