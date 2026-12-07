# Coimbra Fàbrica — Compres

Prototip local v0.1. Sense dependències externes. Obre index.html en un navegador per provar les sol·licituds, el catàleg editable i els estats. Les dades es desen al navegador (localStorage); no s'intercanvien entre tauletes. El botó de correu obre el client de correu amb el missatge preparat: cal enviar-lo manualment. El logotip oficial es pot carregar des de Configurar.

## Publicació web

A GitHub Pages: Settings → Pages → Deploy from a branch → main / (root) → Save. La ruta de l'aplicació serà /LyzarysAPK/coimbra-fabrica/. Si ja hi ha una publicació, no canviïs la configuració sense revisar-la. Alternativament, publica aquesta carpeta en un servidor HTTPS. A Chrome Android, obre l'adreça publicada i tria Instal·la l'aplicació o Afegeix a la pantalla d'inici si està disponible.

## Abans de producció

Cal base de dades compartida, autenticació i permisos, còpies de seguretat i un servei de notificacions automàtic. No introduïu dades sensibles en el prototip. No hi ha credencials al repositori.
