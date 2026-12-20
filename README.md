<p align="center"><img src="images/banniere.webp" width="100%" alt="Maquette 3D d'une ligne de remplissage avec deux robots, dans GC-SUITE"></p>

<p align="center"><img src="images/logo.png" width="72" alt="Logo GC-SUITE"></p>

<h1 align="center">GC-SUITE</h1>

<p align="center">
<b>Le logiciel d'automatisme pour l'enseignement.</b><br>
GRAFCET, GEMMA, pupitre, maquette 3D et simulation dans une seule application.
</p>

<p align="center">
<a href="../../releases/latest">Télécharger</a> ·
<a href="#vidéo">Vidéo</a> ·
<a href="#fonctionnalités">Fonctionnalités</a> ·
<a href="../../releases">Notes de version</a> ·
<a href="#mentions-légales">Mentions légales</a>
</p>

<p align="center">
<img src="https://img.shields.io/github/v/release/Diabolo-24/GC-SUITE?label=version&color=2f7ddb" alt="Dernière version">
<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2f7ddb" alt="Windows 10 ou 11">
<img src="https://img.shields.io/github/downloads/Diabolo-24/GC-SUITE/total?label=t%C3%A9l%C3%A9chargements&color=2f9e64" alt="Nombre de téléchargements">
<img src="https://img.shields.io/badge/usage-gratuit-2f9e64" alt="Usage gratuit">
</p>

<div align="center">

| 6 robots | 11 outils | 30 élèves | 2 langues | 1 fichier |
|:---:|:---:|:---:|:---:|:---:|
| en 3D | de robot | par évaluation | français, anglais | sans installation |

</div>

## Présentation

<table>
<tr>
<td width="50%">

GC-SUITE réunit tout ce qu'il faut pour étudier un système automatisé : on dessine le GRAFCET, on construit le pupitre et la machine en 3D, puis on lance la simulation de l'ensemble.

Il s'adresse aux élèves et aux étudiants (bac pro, BTS, IUT) comme aux enseignants qui préparent leurs séances, leurs corrigés et leurs évaluations.

**[Télécharger la dernière version](../../releases/latest)**

</td>
<td width="50%"><img src="images/simulation.webp" width="100%" alt="Un GRAFCET, son pupitre et sa machine en cours de simulation"></td>
</tr>
</table>

## Par où commencer

| Je veux | Aller à |
|---|---|
| Installer le logiciel | [Téléchargement](#téléchargement) |
| Le voir fonctionner | [Vidéo](#vidéo) |
| Savoir ce qu'il fait | [Fonctionnalités](#fonctionnalités) |
| Savoir ce qui change dans la 3.6 | [Notes de version](../../releases/latest) |
| Apprendre à m'en servir | Menu **Aide** du logiciel, illustré, et tutoriels guidés |

## Vidéo

https://github.com/user-attachments/assets/c8c5e3c2-0c91-478d-b81e-fc6c22a5c656

Cette vidéo présente la version 3.5. Elle est aussi disponible en haute qualité : [GC-SUITE-presentation.mp4](video/GC-SUITE-presentation.mp4).

## Téléchargement

1. Ouvrez la [dernière version](../../releases/latest) et téléchargez `GC-SUITE.exe`.
2. Lancez-le : aucune installation n'est nécessaire (Windows 10 ou 11).

**Téléchargement bloqué ?** (réseau d'établissement, antivirus) Prenez le fichier `.zip` de la même version : clic droit, **Extraire tout**, puis lancez `GC-SUITE.exe` depuis le dossier extrait.

**« Éditeur inconnu » ?** Le fichier n'est pas signé numériquement, Windows peut donc afficher cet avertissement. Cliquez sur **Exécuter** (ou sur **Informations complémentaires**, puis **Exécuter quand même**).

Le logiciel indique lui-même sur l'écran d'accueil s'il existe une version plus récente. Téléchargez GC-SUITE uniquement depuis cette page.

<details>
<summary><b>Vérifier le fichier téléchargé (facultatif)</b></summary>

<br>

Chaque version publiée indique l'empreinte SHA-256 de son `GC-SUITE.exe` : une suite de 64 caractères calculée à partir du contenu du fichier. Si un seul octet change, l'empreinte devient complètement différente. Comparer les deux empreintes permet de s'assurer que l'on a exactement le fichier publié.

1. Dans la page de la version (section [Releases](../../releases/latest)), repérez la partie **Vérification** et l'empreinte affichée.
2. Ouvrez le dossier où se trouve `GC-SUITE.exe` (en général **Téléchargements**).
3. Cliquez dans la barre d'adresse de l'explorateur, tapez `powershell` puis appuyez sur **Entrée** : une fenêtre PowerShell s'ouvre directement dans ce dossier.
4. Tapez la commande suivante puis appuyez sur **Entrée** :

   ```powershell
   Get-FileHash .\GC-SUITE.exe
   ```

5. Comparez la valeur de la colonne **Hash** avec l'empreinte de la page de la version.

Si les deux valeurs sont identiques, le fichier est l'original. Si elles diffèrent, supprimez le fichier et téléchargez-le de nouveau depuis cette page.

Si le fichier téléchargé porte un autre nom (par exemple `GC-SUITE (1).exe`), adaptez la commande : `Get-FileHash ".\GC-SUITE (1).exe"`.

</details>

## Fonctionnalités

### GRAFCET

<table>
<tr>
<td width="50%" valign="top">

<img src="images/lien.webp" width="100%" alt="Une liaison tracée entre une étape et une transition">

**Dessiner**<br>
Étapes, transitions, actions, divergences ET / OU, temporisations, actions mémorisées S et R. Les règles sont vérifiées pendant la saisie et chaque erreur est expliquée.

</td>
<td width="50%" valign="top">

<img src="images/simuler.webp" width="100%" alt="Un GRAFCET en simulation, étape active en surbrillance">

**Simuler**<br>
Pas à pas ou en continu : l'étape active, les transitions franchissables et les variables restent visibles.

</td>
</tr>
</table>

### Pupitre et maquette 3D

<table>
<tr>
<td width="50%" valign="top">

<img src="images/percage.webp" width="100%" alt="Simulation d'un poste de perçage avec son pupitre">

**Piloter la machine**<br>
Boutons, voyants, sélecteurs, arrêt d'urgence, compteurs : le pupitre commande directement la simulation.

</td>
<td width="50%" valign="top">

<img src="images/edit3d.webp" width="100%" alt="Un convoyeur posé dans l'atelier de maquettes 3D">

**Construire en 3D**<br>
Vérins, convoyeurs, capteurs, usinage : on glisse les objets dans la scène et on les règle.

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

<img src="images/logi.webp" width="100%" alt="Centre logistique 3D en marche">

**Convoyeurs et logistique**<br>
Aiguillage, ascenseur, virages, tri : des exemples complets prêts à ouvrir.

</td>
<td width="50%" valign="top">

<img src="images/robots.webp" width="100%" alt="Cellule à deux robots en marche">

**Robots**<br>
6 modèles et 11 outils, animés en temps réel pendant la simulation.

</td>
</tr>
</table>

### GEMMA et projets

<table>
<tr>
<td width="50%" valign="top">

<img src="images/gemma.webp" width="100%" alt="Une boucle de marche animée sur le GEMMA">

**GEMMA**<br>
Le guide des modes de marche et d'arrêt, avec ses boucles animées et le passage vers le GRAFCET.

</td>
<td width="50%" valign="top">

<img src="images/projet.webp" width="100%" alt="Plusieurs GRAFCET d'un même projet affichés côte à côte">

**Projets**<br>
Plusieurs GRAFCET qui évoluent ensemble : sécurité, conduite, production, tâches.

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

<img src="images/ante.webp" width="100%" alt="Tableau des antériorités et chronogramme">

**Antériorités**<br>
Le tableau donne la lecture, le chronogramme, le chemin critique et le GRAFCET de coordination.

</td>
<td width="50%" valign="top">

<img src="images/vars.webp" width="100%" alt="Tableau des variables avec adresses automate">

**Variables et PDF**<br>
Trois points de vue (opérative, commande, automate), import et export, documents PDF avec cartouche.

</td>
</tr>
</table>

### À plusieurs, en réseau local

<table>
<tr>
<td width="50%" valign="top">

<img src="images/partage.webp" width="100%" alt="Plusieurs personnes modifient le même GRAFCET">

**Travailler à plusieurs**<br>
Le même document modifié en direct par plusieurs PC, avec le pointeur nommé et les droits de chacun.

</td>
<td width="50%" valign="top">

<img src="images/salon.webp" width="100%" alt="Le salon des joueurs avant un défi">

**Défis GRAFCET**<br>
Un quiz en direct jusqu'à 8 joueurs : épreuves chronométrées, de Facile à Expert.

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

<img src="images/quiz.webp" width="100%" alt="Une question de défi avec quatre réponses">

**Des épreuves variées**<br>
Questions, logique, divergences, et exercices à faire dans l'éditeur : compléter, réparer, construire.

</td>
<td width="50%" valign="top">

<img src="images/classement.webp" width="100%" alt="Le classement après une épreuve">

**Classement et niveaux**<br>
Points selon la rapidité, séries, médailles et rangs. Les noms affichés sont fictifs.

</td>
</tr>
</table>

### Évaluation

<img src="images/prof.webp" width="100%" alt="Tableau du professeur avec les notes des élèves en direct">

**Une interrogation notée sur 20, jusqu'à 30 élèves.** Le professeur voit l'avancement et les notes en direct, puis télécharge le PDF de la classe et le corrigé détaillé de chaque copie. Les notes sont enregistrées au fur et à mesure, et un élève coupé du réseau retrouve sa copie sur le même PC. Les noms affichés sont fictifs.

### Et aussi

- Interface en français et en anglais (les défis et les évaluations restent en grande partie en français).
- Deux modes d'interface : Basique pour débuter, Étendu pour aller plus loin.
- Tutoriels guidés, exemples prêts à ouvrir et aide illustrée.

## Crédits

| | |
|---|---|
| Conception et développement | Quentin Vasseur |
| Ressources | BTS CRSA, lycée Condorcet |
| Développé avec | Claude, assistant IA d'Anthropic |
| Composant tiers | Microsoft Edge WebView2 (affichage de l'interface), © Microsoft Corporation |

## Mentions légales

**Éditeur**
GC-SUITE est édité par Quentin Vasseur, à titre personnel et non commercial.

**Hébergement**
Le projet et les fichiers à télécharger sont hébergés par GitHub, Inc., 88 Colin P. Kelly Jr. Street, San Francisco, CA 94107, États-Unis.

**Propriété intellectuelle**
© 2026 Quentin Vasseur. Tous droits réservés.
Le logiciel, son interface, ses visuels et la vidéo de présentation sont protégés par le droit d'auteur. Le téléchargement et l'utilisation de GC-SUITE sont gratuits. Toute copie, modification, décompilation ou redistribution, en tout ou partie, est interdite sans l'accord écrit de l'auteur.
GC-SUITE est un logiciel à but éducatif : il ne doit pas être vendu ni intégré à une offre commerciale.
Les conditions complètes figurent dans le fichier [LICENSE](LICENSE).

Le GRAFCET (norme IEC 60848) et le GEMMA sont des outils de description normalisés ou publics ; GC-SUITE n'est affilié à aucun organisme de normalisation. Les noms Microsoft, Windows, GitHub, Claude et Anthropic appartiennent à leurs propriétaires respectifs.
Les robots et machines des maquettes 3D sont des modèles génériques dessinés pour l'enseignement ; ils ne représentent aucun produit ni aucune marque de constructeur.

**Absence de garantie**
GC-SUITE est fourni « tel quel », sans garantie d'aucune sorte. C'est un outil d'apprentissage et de simulation : il ne doit pas servir à piloter une installation réelle. L'auteur ne pourra être tenu responsable d'un dommage lié à son utilisation.

**Données personnelles**
GC-SUITE ne collecte aucune donnée personnelle et n'en envoie aucune à l'auteur ni sur internet. Les fichiers et le profil (prénom, mode d'interface) restent sur l'ordinateur de l'utilisateur.
En partage, en défi ou en évaluation, le nom affiché, le document et les réponses circulent uniquement entre les ordinateurs participants, sur le réseau local. Pour une évaluation, les noms, les copies et les notes sont enregistrés sur l'ordinateur du professeur ; seule la dernière évaluation est gardée et elle peut être supprimée depuis « À plusieurs ». Une copie commencée est aussi gardée sur l'ordinateur de l'élève jusqu'à ce qu'elle soit rendue.
La seule connexion à internet sert à vérifier l'existence d'une nouvelle version auprès de GitHub ; comme pour toute requête web, GitHub reçoit alors l'adresse IP de l'ordinateur.
