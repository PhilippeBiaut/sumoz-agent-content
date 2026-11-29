# Sumoz Agent Content

Une suite de commandes `/sumoz-*` pour Claude Code : écrire, améliorer, vérifier
et planifier du contenu de blog. Un seul fichier à télécharger, rien d'autre à
installer.

## Ce qu'il vous faut

- Windows 64 bits (10 ou 11).
- [Claude Code](https://claude.com/claude-code) déjà installé.

## Installation

1. Téléchargez `sumoz.exe` depuis la page
   [Releases](../../releases/latest).
2. Ouvrez PowerShell dans le dossier où se trouve le fichier, puis lancez :

   ```powershell
   .\sumoz.exe install
   ```

3. Redémarrez Claude Code.

Au premier lancement, Windows peut afficher « Windows a protégé votre
ordinateur », parce que le fichier n'est pas signé. Cliquez sur
« Informations complémentaires », puis « Exécuter quand même ».

L'installation copie 35 skills et 5 agents dans votre profil Claude
(`%USERPROFILE%\.claude`). Elle ne touche à aucun fichier qu'elle n'a pas
elle-même installé.

## Premier pas

Dans Claude Code, tapez :

```
/sumoz-help
```

Le guide vérifie l'installation, vous pose quelques questions et vous propose
la commande à lancer.

## Quelques commandes

| Commande | Ce qu'elle fait |
|---|---|
| `/sumoz-help` | Guide de première utilisation |
| `/sumoz-write <sujet>` | Écrit un article complet |
| `/sumoz-analyze <fichier>` | Note un article sur 100 et liste les corrections |
| `/sumoz-rewrite <fichier>` | Réécrit et optimise un article existant |
| `/sumoz-rater <url ou fichier>` | Note une page à la manière d'un Quality Rater |
| `/sumoz-rater-sitemap <url du sitemap>` | Note les pages d'un sitemap et livre un classeur Excel |
| `/sumoz-lexique <url du sitemap>` | Construit un lexique de A à Z à partir des pages d'un site |
| `/sumoz-brief <sujet>` | Prépare un brief de contenu |
| `/sumoz-strategy` | Construit une stratégie éditoriale |

La liste complète :

```powershell
& "$env:USERPROFILE\.claude\skills\sumoz\bin\sumoz.exe" commands
```

## Mise à jour

À partir de la version 0.1.2, une commande suffit :

```powershell
& "$env:USERPROFILE\.claude\skills\sumoz\bin\sumoz.exe" update
```

Elle télécharge la dernière version, vérifie son empreinte, l'installe, puis
vous demande de redémarrer Claude Code. Ajoutez `--check` pour seulement savoir
si une nouvelle version existe. La mise à jour n'est jamais automatique.

Depuis une version plus ancienne (0.1.0 ou 0.1.1), téléchargez la nouvelle
version de `sumoz.exe` et relancez `.\sumoz.exe install`, puis redémarrez
Claude Code.

## Claude Code dans le cloud

Une session Claude Code sur le web tourne sous Linux et ne charge que les
skills présentes dans le dépôt. À partir de la version 0.1.4, installez donc
sumoz dans le dépôt, depuis votre poste :

```powershell
& "$env:USERPROFILE\.claude\skills\sumoz\bin\sumoz.exe" install --project C:\chemin\vers\mon-depot
```

Commitez et poussez le dossier `.claude`, puis ouvrez le dépôt dans Claude Code
sur le web. Au démarrage de la session, un hook télécharge le binaire Linux de
la même version et vérifie son empreinte. Sur votre poste, ce hook ne fait rien.

Les commandes qui lisent des sites (`/sumoz-rater`, `/sumoz-rater-sitemap`, la
recherche) demandent que l'environnement cloud ait un accès réseau complet, ou
que les domaines à lire y soient autorisés. Par défaut, seuls GitHub et les
registres de paquets sont joignables.

Après chaque mise à jour de sumoz, relancez la commande et commitez. Pour
retirer sumoz du dépôt : la même commande avec `uninstall --project`.

## Désinstallation

```powershell
& "$env:USERPROFILE\.claude\skills\sumoz\bin\sumoz.exe" uninstall
```

## Vérifier le téléchargement

Chaque version est publiée avec un fichier `sumoz.exe.sha256`. Pour comparer :

```powershell
Get-FileHash .\sumoz.exe -Algorithm SHA256
```

## Fonctions optionnelles

Certaines commandes utilisent vos propres comptes et clés, et demandent
toujours votre accord avant un appel payant :

- images générées et audio : une clé d'API Gemini ;
- données Google (`/sumoz-google`) : vos identifiants Google ;
- `/sumoz-notebooklm` : un navigateur Chrome ou Edge et votre compte Google.

Tout le reste fonctionne sans aucune clé.
