![EMSI Connect prototype](docs/assets/banner.svg)

# EMSI Connect — Prototype Flutter

Application pédagogique consacrée aux interfaces d'un espace étudiant : accueil, cours, profil, navigation, formulaires et multimédia. Ce dépôt présente la version **locale**, sans backend d'authentification.

**Flutter · Dart · Material 3 · Image Picker · Record · AudioPlayers**

La [version Supabase](https://github.com/zakariaeshabi/EMSI_Connect_Supabase) ajoute l'authentification distante et les tâches persistantes.

## Parcours disponibles

- Tableau d'accueil et navigation par menu latéral.
- Cours et consultation d'informations étudiantes fictives.
- Formulaires de connexion et d'inscription avec validation locale.
- Profil, préférences d'affichage et thème clair/sombre.
- Sélection d'image, enregistrement audio et lecture selon les permissions de la plateforme.

L'inscription valide un formulaire et ne crée aucun compte distant. La connexion locale permet de parcourir le prototype ; elle ne constitue pas un mécanisme de sécurité.

## Architecture

~~~mermaid
flowchart TB
  M[MaterialApp / Thème] --> H[Accueil]
  H --> C[Cours]
  H --> P[Profil et détails]
  H --> A[Multimédia]
  H --> S[Paramètres]
  L[Formulaires locaux] --> V[Validators]
  L --> H
~~~

## Démarrage

Installer Flutter avec un SDK Dart compatible avec **^3.13.5**, tel que déclaré dans pubspec.yaml. La branche principale de ce dépôt s'appelle **zakaria**.

~~~bash
git clone --branch zakaria https://github.com/zakariaeshabi/Trying_flutter.git
cd Trying_flutter
flutter doctor
flutter pub get
flutter run
~~~

Pour le navigateur : **flutter run -d chrome**. La caméra et le microphone demandent des permissions ; les capacités varient entre Android, iOS, web et les plateformes desktop.

## Structure

~~~text
lib/main.dart               Application et thèmes
lib/screens/                Accueil, cours, profil, formulaires, multimédia
lib/utils/validators.dart   Validation des champs
assets/images/              Ressources d'interface
test/widget_test.dart       Tests de widgets
android/ ios/ web/          Projets de plateforme
~~~

## Vérification

~~~bash
flutter analyze
flutter test
~~~

Les tests existants concernent l'accueil et le profil. Les interactions matérielles et permissions demandent une vérification sur appareil. Les données affichées dans le profil sont des exemples ; cette version ne fournit pas de synchronisation serveur.

## Sécurité et contribution

Consulter [SECURITY.md](SECURITY.md) pour la configuration locale et les signalements. Pour proposer une modification, ouvrir une branche avec une description du problème, les changements et les vérifications effectuées. Utiliser uniquement des données fictives dans les exemples et captures.

## Autres projets

[SmartRecruit IA](https://github.com/zakariaeshabi/SmartRecruitIA) · [SmartParking Android](https://github.com/zakariaeshabi/SmartParking-project) · [API SmartParking](https://github.com/zakariaeshabi/smartparking-backend) · [Med-RDV](https://github.com/zakariaeshabi/Med-RDV) · [EMSI Connect](https://github.com/zakariaeshabi/EMSI_Connect_Supabase) · [Prototype Flutter](https://github.com/zakariaeshabi/Trying_flutter)
