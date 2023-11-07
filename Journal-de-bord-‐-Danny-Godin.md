Réflexions de design, intégration et programmation de Harker's Quest

# 7 novembre 2024
Le projet commencera officiellement à 13h aujourd'hui.
Vu que ce projet sera basé sur une approche de théorie ancrée, l'explicitation des a priori et biais est nécessaire au processus. Cette entrée de journal est donc dédiée à fournir tout le contexte pré-projet possible pour les lecteurs.
De même, si d'autres chercheur.se.s utilisent un jour ce journal comme donnée de recherche, ce sera avec une meilleure compréhension du contexte.

Justin, Mathieu et moi-même avons déjà eu une rencontre non-officielle mardi dernier, question de répondre à des questions d'ordre adminstratif, mais aussi pour discuter du projet.

Avant de ce lancer dans Harker's Quest, j'avais déjà :

## Travailler sur une version du projet
L'envie de créer un jeu d'aventure graphique "à la _Police Quest_" racontant l'histoire du roman n'est pas récente. J'avais, utilisant _Adventure Game Studio_ (_AGS_) déjà fait la tentative avant. L'idée n'est pas venue de l'envie directe d'adapter le roman, quoique le sujet de l'adaptation est un de mes intérêts, mais plutôt d'une opportunité et d'une limitation.

La production d'asset 2D, vu mon expérience, est longue et fastidieuse. Je n'ai pas la capacité de dessiner/animer des images à un niveau de qualité respectable, surtout dans une période de temps raisonnable. Ceci a considérablement refroidi mes ambition de création de jeux vidéo dans plusieurs projets.
Comme j'ai grandi avec les jeux de Sierra (principalement _Police Quest_ et _King's Quest_), j'y rejoue de temps à autre. Très peu de jeux récents utilisent ce style visuel. Même Sierra avait arrêté de l'utiliser dès que la technologie leur permettait de faire autre chose. La jouabilité, particulièrement l'analyse de texte (_text parser_) et les mille et une façons d'échouer, est aussi inutilement compliquée et frustrante dans le contexte moderne.
J'affectionne particulièrement le look "PC 1985", surtout dans un jeu d'aventure. L'environnement est épuré, j'ai l'impression que je peux interagir avec tout ce que je vois. Qui plus est, je peux, moi-même, créer des images de ce calibre dans des délais raisonnables.
L'analyse de texte et le spectre de l'échec constemment à nos côtés correspond bien à mon style de jeu (j'essaie quelques combinaisons, j'abandonne, je trouve un guide/soluce et la solution à mon problème, j'évalue si j'aurais pu trouver moi-même la solution, je bougonne et je continue à jouer). Selon les entrevues que j'ai pu lire sur le type de plaisir que Roberta Williams avait à jouer à des jeux vidéo, l'exploration des possibles solutions, aussi farfelues soient-elles, était au centre de son expérience. Williams n'avait pas de soluce, elle avait du temps à consacrer à ce plaisir plutôt masochiste. L'approche est différente, le résultat aussi, mais le produit qui réponds à ces désirs est semblable.
L'expérience de ces jeux pourrait être décrite comme un puzzle avec un nombre indéterminé de solutions et l'impression constante qu'on sera puni pour quelque chose d'imprévu.

J'ai ensuite fait la connexion entre cette expérience et la 'vie' fictive de Jonathan Harker, ce pauvre jeune homme, nouvellement avocat et sur le chemin traditionnel du succès, mêlé à une histoire surnaturelle complètement en dehors de son champ de compétence, qui fait preuve d'une résilience sans pareil et surmonte l'adversité.

Dans ma première version de "_Harker's Quest_", les casse-têtes sont tous liés à deux thèmes : la conformité et la bureaucratie.
Il me semble que ce sont les types de défis qu'Harker s'imposerait dans la vraie vie. Se raser avant d'aller travailler, mettre les contrats dans un dossier bien rangé, arriver à l'heure au travail, filtrer une grande quantité de données sur les clients de la firme pour répondre à des tâches précises.
Je souhaitais créer une situation dans laquelle le ou la joueuse allait être suffisemment submergé.e dans les données que lorsque le nom de Dracula apparait, on aura un moment de panique. Réalisant que le jeu nous a parfaitement entraînés à répondre à ses besoins, on repasse à travers les mêmes étapes pour atteindre une solution qui nous enverra, on le sait vu que l'histoire est si bien connue, directement dans la sombre aventure qui attend Jonathan.
Le design du processus, plutôt bancal à y repenser, requiert que le ou la joueuse reçoive une liste de critères pour trouver la bonne propriété pour notre client. On consulte alors une carte de ville (Londres ou Exeter), identifiant une liste de propriétés dans le bon quartier (centre, Nord, Sud, Ouest ou Est). Ces propriétés sont codées (p.ex: A23456), un code que l'on peut déchiffrer à l'aide d'un guide (_ledger_) pour obtenir le nom du propriétaire vendeur. Ensuite, on pourra consulter les dossiers clients, divisés par tiroir et triés alphabétiquement, pour obtenir l'année de construction. Avec tous ces détails, on peut confirmer qu'une propriété correspond bien aux demandes.
En testant la chaîne d'événements, je me suis rendu compte que je prenais une quantité surprenante de notes sur un calepin. Une approche potentiellement intéressante (le jeu _Signal & Echo_, actuellement en développement, en a fait son cheval de bataille), mais il me semblait utile de revisiter les mécaniques pour trouver une approche plus intéressante.
Le thème de la mémoire soutient la méta-histoire de Dracula. Tout est noté dans un journal ou dans une lettre; les écrits restent. Le mythos du roman suggère que Mina a donné à Bram Stoker ce qu'on appelera les 'Harker Files' pour qu'il en fasse un roman. C'est une activité qui me semblait bien ancrée dans l'action du livre. J'avais l'ambition de créer une mécanique de mémoire, forçant le ou la joueuse à trouver un moment et un endroit pour noter les événements de la journée dans le journal de Jonathan avant qu'il n'oublie ce qui s'était passé.
L'idée de faire écrire le ou la joueuse me semblait problématique (comment je sais que la bonne chose est écrite ? pourquoi c'est plaisant ?), mais une 'barre de mémoire' me semblait très mécanique aussi.
Toutefois, le concept de carnet de notes m'a inspiré. Lorsqu'une information importante arrive (on le communiquera au ou à la joueuse par un signe clair mais possible à ignorer), on pourra entrer la commande 'Note' pour mettre la bonne information dans un carnet de note. Ensuite, en consultant le carnet, on peut sélectionner un mot que l'on pourra utiliser dans le text parser. Le mot mémorisé disparaitra au bout de quelques secondes. La maîtrise du processus était surprenamment intrigante.
Par manque de temps, j'ai laissé tombé le projet, mais la base était déjà là pour être utilisée dans le futur. Ce futur est arrivé.

## The New Annotated Dracula
Par Leslie S. Klinger

Klinger est un de ces érudits qui édite des versions annotées des classiques de la littérature, dont Dracula. Le niveau de détails sur le contexte historique réel de l'Europe victorienne et sur les notes de Stoker rédigées dans les diverses versions du manuscrit du roman permettent d'extrapoler un prologue intéressant. Encore plus de matière permettrait de donner vie au voyage en train d'Harker, mais ce sera pour un prochain projet !
Néanmoins, la lecture de la version annotée de Klinger m'a permis de révalider certaines informations que j'avais mal comprises ou inventées en présumant que le manque de détails laissait place à l'interprétation.
Je ne suis évidemment pas le premier à tenter d'extraire un nouveau récit des notes rejetées de Stoker. _Anno Dracula_, que je ne connais pas, semble avoir pris en compte (et mis en scène) toutes ces bribes d'information.
Le cas de Kate Reed me semble être un bon exemple. Alors que je découvrais ce personnage, j'ai présumé qu'il s'agissait de l'institutrice pour qui Mina travaillait avant son congé d'été. Le seul contexte que j'avais était que dans une première version du manuscrit, elle correspondait avec Lucy et lui racontait que Jonathan rendait visite à Mina à l'école. Lisant plus loin, on comprend que Reed est une amie d'enfance de Lucy et Mina, qu'elle travaille aussi à la même école que Mina, mais qu'elle semble être son égale. Reed apparaît dans différentes adaptations de Dracula, souvent comme un personnage aventurier, dont une photographe reporter.
Il me semble donc que pour se distinguer des autres adaptations, _Harker's Quest_ devrait miser sur la sobriété de ses extrapolations.

## En conclusion
Lors de notre rencontre, j'ai exposé mes réflexions et conclusions. J'anticipe qu'elles seront suivies, vu mon rôle d'initiateur et chercheur principal du projet.
On créera un jeu d'aventure graphique (pas un _point-and-click_, mais je suspecte que la facilité d'utiliser le moteur AGS pour cliquer sur des éléments à l'écran finira par s'infiltrer dans les mécaniques.) utilisant le style artistique de Sierra dans les années 1980. L'objectif de ce choix stylistique est d'accélérer la production, mais aussi de contextualiser les mécaniques (et de miser sur la nostalgie).
Un aspect qui semble avoir rejoint mes co-créateurs est l'aspect '_save early save often_' des jeux de Roberta Williams. En effet, cette devise suggérait qu'à tout moment, notre protagoniste pourrait mourir de façon surprenante, parfois pour un mauvais choix, parfois à cause d'une mauvaise manœuvre. Je crois qu'on prendra toutes les occasions possibles pour mettre en scène du _gore_ pixélisé.
Sinon, nos discussions nous ont menés à une catégorisation des défis des jeux produits dans les années 1980 chez Sierra :
* **Suivre la procédure** : cet aspect était plus souvent lié à la protection contre le piratage, forçant les joueurs à utiliser le manuel d'instruction (qui coûtait cher à photocopier) pour réussir certains défis.
* **_Inventory puzzles_** : Trouver le bon objet à utiliser au bon endroit est un défi classique et se retrouve souvent au centre de la progression et de la _gameplay loop_ des jeux d'aventure graphique de l'époque. On s'en servait pour amener les joueur·se·s à explorer et découvrir tous les recoins de l'univers accessible.
* **Éviter le danger** : Quoiqu'en dehors de la boucle de progression, les dangers étaient des créatures qui apparaissaient soudainement et forçaient les joueur·se·s à sortir de l'endroit rapidement (sous peine de devoir 'recharger la partie').

## Après la séance de travail
Nos discussions ont été particulièrement fructueuses. Il est clair que nous tentons de récupérer les éléments les plus intéressants du projet préalablement mentionnés. J'ai également décidé de reprendre le même projet AGS.

Nous avons dressé une liste exhaustive des scènes en effectuant des cycles de conception, en partant du lieu (le fond à dessiner), en passant par ce qui s'y déroule et en définissant les objectifs. Les détails restent encore flous, mais je crois que Mathieu pourra facilement créer des organigrammes pour chaque scène, ce qui guidera la production et la programmation.

Justin semble satisfait des personnages et établit déjà une ligne directrice de qualité pour les environnements. Il se montre optimiste quant à la possibilité de produire rapidement toutes les scènes en adaptant l'architecture et en ajoutant des éléments pour les personnaliser.

Nous disposons donc d'une liste d'emplacements, de défis, de personnages et d'objets. Aucun des défis ne me semble s'écarter des mécaniques que j'avais déjà mises en place dans ma première version du jeu. Il s'agira de modulariser le code pour l'adapter à toutes les situations.

J'ai rédigé le manifeste artistique pour le jeu. L'exercice est intéressant, mais je ne sais pas encore dans quelle mesure nous réussirons à nous y référer (ni comment). Une partie essentielle de la rédaction, selon moi, a consisté à mettre en avant certains mots pour en faire des piliers du design. Ceux-ci sont : perspectives individuelles, actions tangibles, atmosphère, destin inévitable, utilisation des thèmes et processus d'adaptation. Nous n'avons pas eu de grand débat sur le contenu du manifeste. Mes co-créateurs admettent ne pas être suffisamment familiers avec le processus pour savoir s'il est bon ou non. Je ne me sentais pas très compétent pour le faire non plus. Je crois que plus nous avancerons, plus la comparaison avec le développement deviendra intéressante.

Lors de mon travail en solo, j'ai remarqué quelques éléments manquants, principalement en réfléchissant, scène par scène, au déroulement de l'action. J'ai pu identifier certains personnages manquants (que nous avions oubliés parce qu'ils représentent essentiellement la scène, comme le caissier du télégraphe, par exemple) et des objets que j'ai développés (chaque ticket de train, chaque photo, etc.).

Étant donné que le travail en est encore à un stade préliminaire, il sera intéressant d'essayer de l'expliquer à notre collègue de Concordia, Jonathan Lessard, lors de la réunion de la semaine prochaine.

### En résumé :
* Nous avons conçu l'ensemble du jeu en survol.
* Nous avons établi une liste des éléments à créer.
* J'ai rédigé le manifeste, mais nous sommes encore incertains quant à son incidence.
* J'ai créé des espaces réservés dans AGS pour les pièces, les objets et les vues (j'ai oublié de créer les personnages, mais je pourrai m'en occuper lorsque j'aurai du temps libre).