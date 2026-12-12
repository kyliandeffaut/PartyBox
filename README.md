# PartyBox

Application de jeux de soirée à jouer entre amis, sur un seul téléphone (Pass & Play) ou chacun sur le sien via des lobbys en ligne. Disponible sur le Google Play Store, avec une version web pour les joueurs iPhone, et maintenue en production.

## Fonctionnalités

- Jeu en local sur un seul appareil, ou en ligne avec des lobbys synchronisés en temps réel via Firebase.
- Un jeu « Le Mot Secret » avec des rôles cachés (Mr White, Infiltré, Civils).
- Une version web qui tient lieu d'application iOS : les joueurs iPhone jouent depuis le navigateur, dans les mêmes lobbys que les joueurs Android.

## Stack technique

- Flutter et Dart, pour le mobile et le web (rendu CanvasKit)
- Firebase, pour l'authentification anonyme et les lobbys en temps réel (Firestore)

## Lancer le projet en local

```bash
flutter pub get
flutter run            # mobile
flutter run -d chrome  # web
```
