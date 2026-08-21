# Media Kit MoneyRadar — version française

`mediakit-fr.html` — fragment HTML autonome, prêt à coller dans WordPress.

## Intégration

Coller **tout le contenu du fichier** dans un bloc **HTML personnalisé** Gutenberg. C'est tout.

Le fichier est volontairement un *fragment*, pas un document : il n'a ni `doctype`, ni `html`,
ni `head`, ni `body`. **Il ne s'affiche donc pas seul dans un navigateur** — c'est normal, ce
n'est pas une page mais un bloc destiné à être injecté dans une page du site.

## Ce que contient le fichier

`<meta viewport>` + un seul `<style>` + un seul `<div class="mrmk-fr v1">`. Rien d'autre.

- CSS natif uniquement. **Pas de Tailwind, pas de CDN, pas de build, aucun JavaScript.**
- Les sélecteurs CSS sont **tous préfixés** `.mrmk-fr.v1` : le fragment ne peut ni modifier
  le thème Astra ni être modifié par lui.
- Variables CSS posées sur le conteneur, pas sur `:root`.
- Responsive en `@container` (largeur de la colonne WordPress) et non en `@media`
  (largeur de l'écran).
- Aucune police chargée : on hérite de la pile du thème.
- Toutes les images sont servies par la médiathèque `moneyradar.org`, préfixées
  `mediakit-logo-*`. Aucune dépendance à un domaine externe.

## Ni header ni footer

Le menu et le pied de page du site s'en chargent. À la place, le CTA « Parlons-en » est
réparti en 4 points de la page : sous les chiffres du hero, en fin de section écosystème, en
fin de section formats, et dans le bloc de contact final.

## Nomenclature

Classes de composants en `mk-*` (`mk-hero`, `mk-eco-card`, `mk-story`…), toujours sous la
racine préfixée. Modificateurs en `--` (`mk-sec--dark`, `mk-tag--cyan`, `mk-btn-lg--ghost`).

## Vérifications faites

Rendu comparé section par section à la version Tailwind d'origine, à 375 / 900 / 1440 px.
Sur la conversion CSS pure, les 12 blocs avaient une hauteur **identique au pixel**. Le
passage à la police du thème décale une seule section de 23 px. Grilles correctes à chaque
rupture, 19 images sur 19 chargées, aucun débordement horizontal.

Le format est par ailleurs déjà éprouvé en production sur `moneyradar.org` : le hub des
calculateurs utilise le même patron, et son `<style>` inline comme ses `@container`
survivent à l'optimiseur CSS du site (Perfmatters *used-css*).

## Points à surveiller

**Quatre logos partenaires** (Trade Republic, Ledger, CyberGhost, Deblock) proviennent de
vignettes basse résolution, 300 à 450 px de large. Corrects à l'affichage (64 px de haut au
maximum) mais un peu justes sur écran retina — à remplacer par les fichiers officiels des
marques dès que possible.

**Le hero est en `min-height: 100vh`**, hérité du design d'origine où la page était autonome.
Dans une page de site il occupera toute la hauteur d'écran sous le menu. C'est un choix
esthétique à valider, pas un bug.

**Un garde `prefers-reduced-motion`** a été ajouté en fin de feuille : il coupe le dégradé
animé du hero, le ticker et le point pulsé pour les visiteurs ayant désactivé les animations
au niveau système. Il n'existait pas dans la version d'origine ; supprimer le bloc `@media`
final si vous n'en voulez pas.

## Historique

L'ancien `index.html` — document complet avec Tailwind 4 compilé dans le navigateur via
`@tailwindcss/browser` — a été supprimé : il était inutilisable dans WordPress. Le
scaffolding Vite/React qui l'accompagnait (`package.json`, `vite.config.ts`, `tsconfig.json`,
`index.css`, `metadata.json`) a également été retiré : aucune de ces dépendances n'était
utilisée par la page, qui chargeait Tailwind depuis un CDN. Tout reste accessible dans
l'historique git.
