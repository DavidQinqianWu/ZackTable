<p align="center">
  <img src="../Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  Un client de bases de données natif pour Mac, pensé pour le développement avec l’IA.
</p>
<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <strong>Français</strong> ·
  <a href="README.es.md">Español</a>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>Proposer une idée</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">Poser une question</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">Signaler un bug</a>
</p>

En allemand, *zack !* *【tsak】* veut dire « et hop ! »

Votre assistant IA vous dit que le ticket est clos. Vraiment ? Appuyez sur **⌘P**, tapez quelques lettres et *zack !* Voilà votre table. Vérifiez le statut, puis les notes associées. Sont-elles toujours là toutes les deux ?

**ZackTable** est un client PostgreSQL léger pour Mac. Je l’ai développé avec SwiftUI et AppKit pour vous offrir une interface native et épurée, agréable à l’œil et rapide à parcourir. L’app est disponible en anglais et en allemand.

- ⌨️ **C’était `created_at` ou `created_on` ?** Au fil de la frappe, l’éditeur SQL vous suggère les tables et les colonnes de votre base. Ouvrez un autre onglet pour comparer les résultats sans perdre votre première requête.
- 🔒 **Vos requêtes vont directement à votre base de données.** À chaque connexion à distance, ZackTable vérifie l’identité du serveur. Les requêtes s’exécutent dans des transactions en lecture seule. Pas de compte ZackTable, pas de collecte de statistiques d’utilisation, pas de programme auxiliaire en arrière-plan.
- ✏️ **Une valeur erronée ? Corrigez-la sur place.** Double-cliquez sur une cellule dans n’importe quelle table dotée d’une clé primaire. Rien n’est écrit tant que vous n’avez pas appuyé sur **⌘S**, vérifié les modifications et confirmé. Les bases distantes sont verrouillées au départ. Pour les modifier, déverrouillez-les avec Touch ID ou le mot de passe de votre Mac.
- 🧹 **Votre Mac, vos règles.** Choisissez **Use Without Saving** pour conserver l’historique de vos nouvelles requêtes uniquement en mémoire vive, ou sélectionnez un dossier pour votre espace de travail. Avant de désinstaller l’app, ouvrez **Settings → Prepare for Uninstall…** pour passer en revue vos espaces de travail et vos préférences. Vous choisissez ce que vous voulez supprimer.

![ZackTable en vue partagée : à gauche, une requête joignant deux tables et ses résultats ; à droite, la table orders, avec des données fictives](../Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## Pourquoi j’ai créé ZackTable

Je voulais savoir où allaient mes requêtes et ce qu’une app de base de données laissait sur mon Mac. Avec ZackTable, vous pouvez le vérifier vous-même.

**Où vont mes requêtes ?** ZackTable envoie vos requêtes SQL directement au serveur PostgreSQL de votre choix. Je ne reçois ni vos requêtes ni leurs résultats et je ne peux pas suivre vos requêtes depuis l’app. Votre serveur peut les consigner dans ses journaux.

**Que reste-t-il sur mon Mac ?** Un espace de travail enregistré contient en clair les paramètres de connexion et les requêtes SQL envoyées, même celles qui ont échoué. Il contient aussi un journal de vos modifications et importations, avec les anciennes et nouvelles valeurs des cellules modifiées. Les résultats des requêtes et le contenu du champ de mot de passe en sont exclus. Ouvrez **Settings → Local Data → Show in Finder** pour retrouver le fichier. Des traces peuvent subsister dans les journaux du serveur, les sauvegardes et les copies synchronisées après la suppression de l’historique local.

**Vérifiez par vous-même.** Enregistrez un nouvel espace de travail et exécutez `SELECT 6 * 7` sur une base de test. Observez les serveurs contactés par ZackTable dans un moniteur réseau. Ouvrez ensuite le fichier de votre espace de travail. Vous y trouverez la requête dans l’historique. Le résultat `42` apparaît dans la grille, sans être enregistré dans le fichier.

## Construisons ZackTable ensemble

💡 **Une seule phrase peut suffire pour votre première contribution.**

Je suis développeur et je vis en Allemagne. Mon assistant IA sait coder en Swift, mais je ne l’ai jamais entendu dire en soupirant « Il faut vraiment que je clique cinq fois pour ça ? » Ça vous rappelle quelque chose ? 😉

Ce que j’aime dans l’open source, c’est que chacun peut faire évoluer les outils qu’il utilise. Le code source de ZackTable est privé, mais la discussion est ouverte à tous.

> « Dans une commande, est-ce que je pourrais cliquer sur `customer_id` pour ouvrir directement la fiche du client ? »

[Partagez votre idée](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) dans la langue de votre choix. Pas besoin d’écrire du code ni d’ouvrir une pull request.

> 🎁 **Si je retiens votre idée, vous pourrez utiliser ZackTable gratuitement à vie**, avec les mêmes mises à jour que les personnes qui ont acheté l’app.

Si Apple autorise les codes promotionnels pour ce programme, je vous enverrai le vôtre en privé dès la sortie de ZackTable sur le Mac App Store. Je vous confirmerai avant le lancement comment obtenir l’app.

<details>
<summary><strong>De votre première idée à votre exemplaire gratuit</strong></summary>

1. **Dites-moi ce qui vous a ralenti.** Que cherchiez-vous à faire ? Comment aimeriez-vous que ça fonctionne ? Si quelqu’un a déjà proposé cette idée, ajoutez votre exemple à la discussion.
2. **Suivez la discussion.** Si je retiens votre idée, je vous y répondrai pour expliquer ce que je compte changer. Une fois la modification publiée, j’y indiquerai le numéro de version et la marche à suivre pour l’essayer.
3. **Obtenez la version complète de l’app.** Si vous recevez un code, [utilisez-le dans le Mac App Store](https://support.apple.com/fr-fr/guide/app-store/fir075860b0c/mac) avant son expiration. Aucun achat, aucune note ni aucun avis ne sont nécessaires.

</details>

**Ne publiez pas de données privées.** Utilisez des exemples fictifs et vérifiez vos captures d’écran avant de les publier. Ne partagez ni mots de passe, ni chaînes de connexion, ni données clients, ni fichiers d’espace de travail.

<p align="center"><strong>Code fast. Check faster. Zack! ⚡</strong></p>
