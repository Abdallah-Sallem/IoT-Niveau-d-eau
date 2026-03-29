# Execution Guide - Membre 3 (Middleware & Logique)

## Livrables crees
- `member3-node-red-flow.json`: export importable du flow Node-RED
- `historique_eau.json`: fichier de stockage historique (JSON lines)

## Taches Membre 3 couvertes
- Configuration broker MQTT (HiveMQ public)
- Flow Node-RED: MQTT In -> Function (conversion) -> Switch (seuil 90%)
- Conversion distance (cm) vers pourcentage de remplissage
- Stockage des mesures horodatees dans `historique_eau.json`

## Etapes d'execution
1. Lancer Node-RED:
   - `node-red`
2. Ouvrir l'editor: `http://127.0.0.1:1880`
3. Installer les noeuds dashboard si absents:
   - Menu -> Manage palette -> Install -> `node-red-dashboard`
4. Importer le flow:
   - Menu -> Import -> choisir `member3-node-red-flow.json`
5. (Optionnel) Configurer WhatsApp CallMeBot:
   - Dans le noeud `Build Critical Alert`, remplacer `{{PHONE}}` et `{{API_KEY}}`
6. Deploy.
7. Publier une distance test en MQTT sur `iot/water/distance`.

## Tests rapides
- Envoyer payload `3` (cm):
  - conversion attendue proche de 90%+ (alerte)
  - enregistrement JSON dans `historique_eau.json`
- Envoyer payload `20` (cm):
  - conversion attendue ~33%
  - pas d'alerte

## Preuve rapport (annexe membre 3)
- Capture ecran du flow Node-RED apres import/deploy
- Fournir le fichier `member3-node-red-flow.json`
