# Catastrophes V2 (Fabric 1.21.1) — rendu custom côté client

**Le mod doit être installé sur le CLIENT et le serveur** (en solo, une seule fois). Fabric API requis.

Commande (OP niveau 2) : `/catastrophe <type> [niveau 1-5] [x y z]`
Types : meteorite, tsunami, ouragan, bombe, seisme, centrale
Sans coordonnées : le bloc que tu regardes. `/catastrophe stop` arrête tout.
`/catastrophe destruction false` : visuels + dégâts aux entités, aucun bloc détruit.
`/catastrophe particules true` : réactive les particules vanilla (coupées par défaut).

Rendu V6 : CORRECTIF MAJEUR (hauteur du sol côté client : tsunami/ouragan/fissures étaient sous terre), textures de fumée/feu refaites,
étalonnage colorimétrique (teinte multiplicative + vignette + bloom par effet).
Vraies textures : déposez vos PNG dans src/main/resources/assets/catastrophes/textures/fx/ (firea.png et smokea.png = atlas 4x4 de 16 images,
glow.png, beam.png, ring.png, rays.png, wave.png, storm.png, cloudt.png = images simples) : ils remplacent les textures générées.
Rendu V5 : flammes et fumée ANIMÉES (flipbooks 16 images), sons avec retard de propagation, tsunami en 3 vagues, mur nuageux et pluie pour l'ouragan.
Rendu V4 : explosions volumétriques (boule de feu qui refroidit, poussière rasante, débris, étincelles), météorite spectaculaire, tsunami qui démarre devant toi.
Rendu V3 : fumée/feu volumétriques (plus de "perles"), dôme de lumière, rayons, bandes de cinéma (bombe, météorite 4-5), écran sous l'eau dans le tsunami.
Rendu V2 : textures générées par code (aucun PNG), faisceaux/sprites additifs, flashs plein écran,
secousse de caméra, vague en maillage lisse, champignon volumétrique, entonnoir d'ouragan, fissures lumineuses.
Fichiers : `client/Tex` (textures), `client/Gfx` (moteur), `client/Effects` (les 6 effets), tout est réglable.

Build : GitHub Actions (JDK 25 dans le workflow) -> jar. Garde le jar sans `-sources`.

Niveaux : 1 à 5 maximum (ex. `/catastrophe ouragan 5`).
