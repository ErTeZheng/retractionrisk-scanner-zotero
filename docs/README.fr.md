# RetractionRisk Scanner for Zotero

[English](../#english) · [简体中文](../#简体中文) · [日本語](../#日本語) · [Español](../#español) · [Français](../#français) · [Deutsch](../#deutsch)

Consultez dans Zotero les rétractations, les commentaires PubPeer, les mentions négatives sur X et Bluesky et les indicateurs de couleur.

### Installation

> **Pour mettre à jour le module, installez le nouveau fichier .xpi par-dessus la version actuelle sans la désinstaller au préalable.**

Téléchargez le dernier fichier .xpi dans Releases. Dans Zotero, ouvrez Tools → Plugins, cliquez sur la roue dentée puis sur Install Add-on From File. Les archives Source code de GitHub ne sont pas des installateurs.

### Couleurs

| Couleur | Signal |
| --- | --- |
| Rouge foncé | Rétractation ou expression de préoccupation. |
| Rouge | Commentaires PubPeer et mentions négatives sur les réseaux, ou mention par un enquêteur en intégrité scientifique. |
| Jaune | Commentaires PubPeer ou au moins 50 mentions négatives cumulées sur X et Bluesky. |
| Gris | Aucun seuil atteint. |

Le rouge est prioritaire sur le jaune. Les exclusions de liste blanche et des actualités/éditoriaux sont conservées ; les données inconnues sont indiquées séparément.

Les critiques invitent à vérifier ; elles ne prouvent pas une fraude et ne justifient pas à elles seules une rétractation.

### Compatibilité

Le paquet autorise Zotero 7–10.

### Données

Les requêtes transmettent le DOI au site web, à PubPeer et à OpenAlex. Aucun PDF, note ou bibliothèque complète n’est envoyé.

### Dépôt

Ce dépôt fournit de la documentation et des fichiers d’installation.
