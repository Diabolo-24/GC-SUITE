# GC-SUITE

GC-SUITE est un logiciel d'automatisme conçu pour l'enseignement. Il réunit dans une seule application tout ce qu'il faut pour étudier un système automatisé : le GRAFCET, le GEMMA, le pupitre de commande, la partie opérative en 3D et la simulation de l'ensemble.

Il s'adresse aux élèves et aux étudiants (bac pro, BTS, IUT) comme aux enseignants qui préparent leurs séances et leurs corrigés.

https://github.com/user-attachments/assets/c8c5e3c2-0c91-478d-b81e-fc6c22a5c656

La vidéo en haute qualité est disponible ici : [GC-SUITE-presentation.mp4](video/GC-SUITE-presentation.mp4).

## Téléchargement

La dernière version se trouve dans la section [Releases](../../releases/latest). Téléchargez `GC-SUITE.exe` puis lancez-le : aucune installation n'est nécessaire.

Si le téléchargement de l'exe est bloqué (réseau d'établissement, antivirus), prenez le fichier `.zip` de la même version : faites un clic droit dessus, choisissez **Extraire tout**, puis lancez `GC-SUITE.exe` depuis le dossier extrait.

Configuration requise : Windows 10 ou 11.

Le fichier n'étant pas signé numériquement, Windows peut afficher l'avertissement « Éditeur inconnu ». Cliquez sur **Exécuter** (ou sur **Informations complémentaires**, puis **Exécuter quand même**).

Le logiciel vérifie lui-même s'il existe une version plus récente et l'indique sur l'écran d'accueil.

Téléchargez GC-SUITE uniquement depuis cette page.

### Vérifier le fichier téléchargé (facultatif)

Chaque version publiée indique l'empreinte SHA-256 de son `GC-SUITE.exe` : une suite de 64 caractères calculée à partir du contenu du fichier. Si un seul octet du fichier change (fichier abîmé pendant le téléchargement, ou modifié par quelqu'un), l'empreinte devient complètement différente. Comparer les deux empreintes permet donc de s'assurer que l'on a exactement le fichier publié.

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

## Fonctionnalités

**GRAFCET**
Éditeur complet : étapes, transitions, actions, divergences ET / OU, commentaires. Les règles de construction sont vérifiées pendant la saisie et chaque erreur est expliquée.

**Simulation**
Le GRAFCET s'exécute pas à pas ou en continu. L'étape active, les transitions franchissables et l'état des variables sont visibles en permanence.

**Trois points de vue**
Un même GRAFCET peut être affiché du point de vue de la partie opérative, de la partie commande ou de l'automate (adresses d'entrées et de sorties).

**GEMMA**
Le guide des modes de marche et d'arrêt, avec ses procédures d'arrêt, de fonctionnement et de défaillance.

**Pupitres**
Construction du pupitre de commande : boutons, voyants, sélecteurs, arrêt d'urgence, compteurs. Le pupitre pilote directement la simulation.

**Maquettes 3D**
Modélisation de la partie opérative (vérins, convoyeurs, capteurs, robots) et animation en temps réel pendant la simulation.

**Projets**
Plusieurs GRAFCET regroupés dans un même projet, capables de se piloter entre eux (sécurité, conduite, production, tâches).

**Outils**
Tableau des variables, tableau des antériorités, export PDF.

**Accompagnement**
Tutoriels intégrés, exemples prêts à ouvrir, et deux modes d'interface : Basique pour débuter, Étendu pour aller plus loin.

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
GC-SUITE ne collecte et n'envoie aucune donnée personnelle. Les fichiers et le profil (prénom, mode d'interface) restent sur l'ordinateur de l'utilisateur. La seule connexion à internet sert à vérifier l'existence d'une nouvelle version auprès de GitHub ; comme pour toute requête web, GitHub reçoit alors l'adresse IP de l'ordinateur.
