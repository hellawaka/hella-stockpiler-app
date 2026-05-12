# hella-stockpiler-app

App desktop de scan Foxhole pour HELLA4EVER, dérivée de Stockpiler.

## Sécurité
- Cette app ne se connecte **jamais** à PostgreSQL.
- Ne mettez **jamais** `DATABASE_URL`, token Discord, ou secrets Railway ici.
- L’app envoie uniquement un `POST HTTPS` vers le bot:
  - `POST /api/stockpiler/scans`
  - secret d’upload (`STOCKPILER_UPLOAD_SECRET`) côté bot.

## Fonctions actuellement en place
- Scan live via hotkey (hérité de Stockpiler).
- Nouveau bouton **Charger une image** (`png/jpg/jpeg/webp`) pour mode test/dev sans Foxhole installé.
- Le scan import image passe par le **même moteur** (`SearchImage` -> `ItemScan`) que le scan live.
- Prévisualisation JSON:
  - bouton **Voir JSON**
  - bouton **Copier JSON**
- Envoi API bot HELLA:
  - champ `Bot URL` (base URL Railway)
  - champ `Upload Secret`
  - auto append `/api/stockpiler/scans` si manquant.

## Payload envoyé
```json
{
  "source": "stockpiler-app",
  "secret": "your-secret",
  "stockpileName": "Nom du stockpile",
  "region": "Region",
  "location": "Location",
  "stockpileType": "unknown",
  "scannedBy": "Pseudo",
  "scannedAt": "ISO_DATE",
  "items": [
    {
      "name": "Basic Materials",
      "quantity": 2500,
      "crates": 25,
      "category": "unknown"
    }
  ]
}
```

## Lancer en local
1. Installer Python 3.10+.
2. Installer dépendances:
```bash
pip install -r requirements.txt
```
3. Lancer:
```bash
python Stockpiler.py
```

## Tests manuels rapides
1. Ouvrir l’app.
2. Cliquer **Charger une image** et sélectionner un screenshot 16/9.
3. Vérifier les résultats dans l’onglet `Results`.
4. Cliquer **Voir JSON** puis **Copier JSON**.
5. Activer `Send To Bot?`, renseigner `Bot URL` + `Upload Secret`.
6. Scanner puis vérifier la réponse dans la console.
