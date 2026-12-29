# EnfantDisparu.bf

Plateforme de signalement et de recherche d'enfants disparus au Burkina Faso.

## Fonctionnalités

- **Signaler** une disparition, ou un enfant trouvé
- **Annonces** : une page partageable pour chaque enfant
- **Zones** : annonces regroupées par zone géographique
- **Retrouvailles** : les enfants retrouvés
- **Ambassadeurs** : candidature, connexion et espace dédié
- **Administration** : gestion des annonces et des ambassadeurs
- **Notifications** : alertes push avec OneSignal

## Technologies

Next.js 15, React 19, TypeScript, Firebase (Firestore, Storage, Cloud Functions), Google Maps, OneSignal, Tailwind CSS, Vitest

## Installation

```bash
cp .env.example .env.local    # puis renseigner les valeurs
npm install
npm run dev
```

L'application s'ouvre sur http://localhost:3000.

Pour l'accès administrateur Firebase, voir [FIREBASE_ADMIN_SETUP.md](FIREBASE_ADMIN_SETUP.md).

## Commandes utiles

| Commande | Rôle |
|---|---|
| `npm run build` | Compiler pour la production |
| `npm test` | Lancer les tests |
| `npm run lint` | Vérifier le code |

## Structure

- `src/app` : pages et routes API
- `src/lib` : accès à Firestore et fonctions partagées
- `functions` : Cloud Functions Firebase
- `firestore.rules`, `storage.rules` : règles de sécurité
- `docs` : documentation

## Documentation

- [Programme ambassadeur](WORKFLOW_AMBASSADEUR.md)
- [Guide du service client](GUIDE_AGENT_SERVICE_CLIENT.md)
- [Configuration TikTok](docs/TIKTOK_SETUP.md)
