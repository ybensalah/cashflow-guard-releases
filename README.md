# 🛡️ Compta Clair — Releases Officielles

**Compta Clair** est un logiciel autonome (**100 % hors ligne**) de pilotage BI, gestion de trésorerie, simulation financière et suivi fiscal conçu pour les **PME et cabinets comptables tunisiens**.

![Version](https://img.shields.io/badge/Version-2.5.1-10b981?style=flat-square)
![Plateformes](https://img.shields.io/badge/Plateformes-Windows%20%7C%20Android-3b82f6?style=flat-square)
![Architecture](https://img.shields.io/badge/Mode-100%25%20Hors%20ligne-111827?style=flat-square)

---

## 📥 Téléchargements (Dernière version — v2.5.1)

| Plateforme | Fichier | Lien direct |
| :--- | :--- | :--- |
| 💻 **Windows (Installateur 64-bit)** | `Compta-Clair-Setup.exe` | [Télécharger pour Windows (Setup)](https://github.com/ybensalah/compta-clair-releases/releases/latest/download/Compta-Clair-Setup.exe) |
| 💻 **Windows (Version Portable)** | `Compta-Clair-Portable.exe` | [Télécharger pour Windows (Portable)](https://github.com/ybensalah/compta-clair-releases/releases/latest/download/Compta-Clair-Portable.exe) |
| 📱 **Android (Smartphone — APK signé)** | `Compta-Clair.apk` | [Télécharger pour Android](https://github.com/ybensalah/compta-clair-releases/releases/latest/download/Compta-Clair.apk) |

> 🌐 **Page officielle de téléchargement :** [Accéder au site web](https://ybensalah.github.io/compta-clair-releases/)  
> 📋 **Historique complet :** [Voir toutes les Releases](https://github.com/ybensalah/compta-clair-releases/releases)

---

## ✨ Nouveautés v2.5.1 & Fonctionnalités principales

- **🔐 Mise à jour obligatoire (Force Update) compatible Offline-First :** Vérification SemVer stricte (`minRequiredVersion`), verrou local persistant hors ligne, écran bloquant Clair/Sombre et **export JSON de secours** intégré.
- **🏷️ Identifiants & binaires Compta Clair unifiés :** `Compta-Clair-Setup.exe`, `Compta-Clair-Portable.exe`, `Compta-Clair.apk` (`tn.comptaclair.app` / `tn.comptaclair.desktop`) et icônes natives Windows/Android régénérées depuis le logo officiel.

- **📊 Hub Tableau de bord BI (4 onglets unifiés) :**
  - **Pilotage BI interactif :** Filtrage croisé style Power BI (périodes, flux, catégories, Top 5 Tiers et tableau drill-down synchronisé).
  - **Trésorerie détaillée & Cash Réel :** Suivi à 13 semaines / 12 mois avec distinction claire entre **Cash Réel Disponible** et **Provisions Fiscales Réservées**.
  - **Analyse financière :** Ratios clés, jauge **Altman Z-Score** et balance âgée.
- **🎛️ Simulateur Stress-Test avancé :**
  - **6 curseurs symétriques calibrés** avec saisie clavier directe et scénarios rapides en 1 clic (*Tension BFR*, *Grosse commande*, *Plan Cash-First*).
  - Synthèse **Avant → Après**, détection automatique du **point de rupture**, comparaison de scénarios épinglés et **export PDF Stress-Test** (marque blanche Cabinet).
- **🎨 Interface Clair & Sombre + Expérience Cabinet-first :** Modes Clair/Sombre natifs, nouvelle identité visuelle **Compta Clair** et gestion multi-dossiers pensée pour les cabinets.
- **🏛️ Module Fiscal Tunisien (Prêt pour Jibaya) :**
  - Déclaration mensuelle automatisée : **TVA** (Immobilisations vs ABS + report de crédit), **Retenue à la Source (RS)** avec génération de **Certificats PDF A4**, **TCL**, **TFP**, **FOPROLOS** et **Droit de Timbre**.
  - **Acomptes Provisionnels** injectés automatiquement dans le prévisionnel (Juin, Septembre, Décembre).
  - **Calendrier Fiscal & Alertes J-5** (PP le 15, PM le 28, CNSS trimestrielle, IS le 25 mars) avec détection de solde rouge.
  - **Simulateur de pénalités de retard** conforme au CDPF (Art. 81 & 82).
- **🧾 Portefeuille Chèques & Traites :** Suivi complet des effets de commerce et de leurs échéances.
- **🔒 100 % Hors ligne & Privé :** Vos données restent stockées localement sur votre appareil, avec export PDF, CSV (UTF-8) et sauvegarde JSON en un clic.

---

## ⚙️ Notes d'installation

- **Windows :** Si Windows SmartScreen affiche un avertissement (éditeur indépendant), cliquez sur **« Informations complémentaires »** puis **« Exécuter quand même »**.
- **Android :** Autorisez l'option **« Installer des applications inconnues »** si votre téléphone le demande lors de l'ouverture du fichier `.apk`.

---

© 2026 **Compta Clair** — Tous droits réservés.
