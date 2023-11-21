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

# 14 novembre 2024
## Matinée (8h30)

Je profite d'une journée tranquille en rendez-vous pour commencer le travail tôt. Je reconnais que me concentrer sur plusieurs projets à la fois modère ma capacité à 'rentrer' dans le flux créatif pour l'un d'entre eux. Mon premier réflexe est d'ouvrir le moteur, même si je n'ai pas de plan ni de tâche claire. Je crois que cela fait partie du rituel de préparation. Si tout est déjà ouvert, alors c'est sur 'ce' projet que l'on travaille. 
### Révision du _flowchart_
Ensuite, j'ai revisité le _flowchart_ de Mathieu. À la lecture, je reconnais quelques différences de point de vue sur la manière dont les choses devraient se produire. Cette réflexion me ramène à l'expérience que nous avons dit vouloir fournir aux joueur.se.s : **être la bonne personne pour la quête**.
L'approche de Mathieu est plus fluide, moins guidée, alors que la mienne maintient la progression du protagoniste dans un chemin serré. Mon réflexe est donc d'ajouter des commentaires au _flowchart_ pour stimuler une conversation entre 'ce qu'il imagine', 'ce que j'imagine' et 'ce qui existe dans le proto initial'. 
En lisant le _flowchart_, j'essaie d'imaginer les mécaniques qui n'existent pas encore. Mathieu semble imaginer beaucoup de _puzzles_ de lecture, ce qui a du sens compte tenu du rôle fictif d'Harker (qui est avocat) et du seul indice de ce qui s'est passé à Londres mentionné dans le roman (Harker va au _British Museum_ pour en apprendre plus sur la Transylvanie avant son départ). 
Pour l'instant, le mot-clé '_read_' est reconnu par le _parser_ et on peut insérer du texte dans les propriétés (_text property: ReadDisplay_) de l'objet d'inventaire. Vu que je doute que nous souhaitions avoir une trop grande quantité d'items d'inventaire, chacun avec son titre de livre particulier (narrativement, ces livres devront rester dans la bibliothèque), je crois que nous devrons avoir un deuxième inventaire d'objets à trouver et choisir. 
Si nous concevons cette mécanique correctement, elle pourrait être utilisée pour trouver les dossiers clients à Exeter, trouver les livres au _British Museum_ et probablement fonctionner pour l'achat des billets de train. 
J'ai ajouté une tâche dans le '_project_' associé à notre projet GitHub. 
### Temps
Aussi, je remarque qu'on utilise le 'temps' relativement souvent : pour arriver à l'heure ou attendre. 
On aura besoin d'une mécanique de temps plus robuste que celle qu'on a en ce moment. Celle-ci pourrait être associée à un endroit ou peut-être même à des objets (par exemple : on peut lire un livre pendant X temps). D'ailleurs, on pourrait associer les informations à un nombre de temps passé sur un livre. Le potentiel est intéressant. 
Je remarque ma tendance à complexifier les opportunités d'utilisation des mécaniques. C'est peut-être aussi ce réflexe qui me poussait, la semaine dernière, à maximiser l'utilisation de chaque endroit. Ma relation avec les mécaniques dites 'exotiques' (celles qui ne sont utilisées que dans une scène ou dans un _puzzle_) est tendue et ce depuis mon passage dans l'industrie du jeu en 2008. Les programmeur.se.s avec qui j'ai travaillé m'ont rapidement fait réaliser que j'avais plus de temps, en tant que designer, qu'eux pour multiplier les tâches à faire. Je crois que je définis mon 'rôle' de designer comme quelqu'un qui sauve du temps. Ironiquement, je discutais avec un collègue qui définissait le rôle de designer comme étant la personne qui crée du travail. Je crois que les deux définitions coexistent et que ma vision du rôle se trouve au croisement de ces chemins : créer du travail optimisé. 
### À faire aujourd'hui (en PM)
On (Justin, Mathieu et moi) a discuté au cours de la semaine des choses à faire aujourd'hui. En plus du _kick-off meeting (KOM)_ auquel nous avons convié mon collègue Jonathan, collaborateur rattaché au projet _Game as Research_, nous voulions discuter des entrées de journaux réflexifs de chacun et des messages de commit, question d'aligner nos méthodes.
Je crois qu'on aura besoin d'un modèle conceptuel pour bien réfléchir. Je proposerai, pour l'instant, les 'paronymes du projet' de Boutinet qui me semble être une manière claire de réfléchir aux accomplissements et réorientations du projet.

# 15 novembre 2024
Cette entrée de journal est mise en ligne plus tard que prévue, vu que l'équipe a travaillé jusqu'à 17h sans remarquer l'avancement du temps. On aura besoin d'une alarme pour s'assurer qu'on se garde du temps pour prendre des notes.

## KOM (du 14 nov)
Nous avons eu le KOM et quelques suggestions fort pertinentes en sont ressorties, dont certaines sur la manière dont Jonathan organise sa documentation pour les jeux d'aventure. Nous lui avons montré le flowchart en détails, mais le modèle d'interaction en survol. Le "modèle d'interaction" était fait sur Miro, il incluait les villes, les endroits à visiter et ce qu'il y avait à faire pour avancer le jeu. La première suggestion de Jonathan, de faire la liste des endroits et objets interactifs était donc à moitié répondue en utilisant ce modèle. Il nous a aussi suggéré d'utiliser du texte en point-form pour détailler les étapes de puzzle. Son argument, fort utile, est que le scénario d'un jeu d'aventure est essentiellement le même que le déroulement du jeu. Mathieu a pris la suggestion à cœur et s'est mis à la définition de chacun des puzzles, en ordre chronologique. Finalement, Jonathan nous a proposé de diviser les éléments de solutions d'un puzzle sur plusieurs endroits et de permettre de résoudre certains puzzles en parallèle. Pour l'instant, on n'en est pas là, mais je crois que ça viendra. Julien a présenté sa liste et son moodboard. Jonathan lui a proposé de considérer les personnages qui ne bougent pas trop comme des éléments de décor. Je ne sais pas si cette suggestion pourra nous sauver du temps, mais je comprends bien pourquoi ce pourrait être utile.

## Programmation
### Puzzle de propriétés
J'ai pu discuter avec Mathieu suite au _KOM_ et nous avons révisé le _puzzle_ des propriétés du proto initial. Nous avons décidé de réduire le nombre de fausses propriétés, mais j'ai encore des doutes que ce soit le meilleur choix. Des _bugs_ de génération procédurale apparaissent dans les démos donc il faudra au moins réparer ça. Qui plus est, je découvre des notes dans le code qui ne sont pas du tout rassurantes. 
### _Wait_
J'ai complété une première version de la mécanique d'attente. Elle est liée au mot-clé : "_Wait_" et permet d'attendre un certain nombre de temps ou jusqu'à une telle heure. Ça semble fonctionner, mais il reste à l'intégrer au déroulement du jeu. 
### _Classify_
Mathieu m'a proposé de créer un mini-jeu de classification de papiers. J'ai proposé un premier _flowchart_ sur le MIRO qui impliquait une interface de choix de paperasse en étape 1 et une classification en étape 2 (puis une validation). 
De manière plus simple, j'ai implémenté une propriété qui regroupe les éléments d'un item d'inventaire. Par exemple, l'item '_legal papers_' qui est un _inventory item_ du jeu est maintenant lié à un dictionnaire de papiers légaux (notamment '_Title page_', '_Articles_' et '_Signatures_'). 
Créer une famille de paperasse classable implique les implémentations suivantes : 
* Créer un dictionnaire (_unsorted_) dans le global script
* Créer un _set_ (_unsorted_) soluce dans le global script avec les titres de document DANS le bon ordre.
* Mettre la propriété '_invContext_' de l'item d'inventaire à '_Classify_'
* Ajuster les fonctions '_interact_' (_case 'organise'_), '_btnInvContext_OnClick_', '_lbClassifiable_OnSelectionChanged_', '_btnClassifyUP_OnClick_', '_btnClassifyDOWN_OnClick_', '_addClassifiableFile_', '_btnClassifyFILEIT_OnClick_' pour inclure la référence à la _fileFamily_ (la _file family_ doit utiliser le nom de l'item, exactement pareil). 

J'avoue que j'avais mes doutes quant à l'expérience que pourrait donner cet interface, mais l'exercice de lire les descriptions de chaque article et les bouger d'haut en bas est définitivement plaisant, d'une manière rappelant celle d'un casse-tête _jigsaw_.

# 17 novembre 2024
J'ai voulu peaufiner quelques aspects du prototype et je me suis engagé dans un trou de lapin qui a finalement duré trois jours. 
## Refonte du système d'assortiment de propriétés
Mon intention était de corriger le système pour trouver les propriétés. Le système en place était fragile, produisait de fausses données et n'était pas commode à modifier. Malheureusement, mon peaufinage s'est transformé en refonte complète. 
De manière intéressante, le temps requis pour refaire le système a été beaucoup moins long qu'à son inception. Je suppose que ça devrait être évident, mais comme on essaie souvent de 'sauver' ce qui est fait et de ne jamais refaire de zéro dans nos projets avec les étudiant.e.s, je découvre des avantages notables : 
* l'intégration avec les autres systèmes est beaucoup plus élégante,
* la gestion des échecs est mieux cernée,
* les modifications sont plus rapides (vu qu'elles sont mieux prévues). 
Le système est plus fluide à l'exécution des puzzles par les joueur.se.s sans perdre de son expérience très bureaucratique. 
## Déplacements
Fort de mon flow de travail, j'en ai aussi profité pour changer le mode de navigation et son intégration avec la mécanique de temps. 
On était arrivé rapidement à la conclusion que la création de la carte de Londres pour gérer le déplacement de notre protagoniste serait trop fastidieuse, donc elle a été remplacée par une interface de dialogue qui s'auto-gère.
On pourra maintenant simplement ajouter et retirer des destinations au moment où Jonathan découvre qu'il devrait y aller. On pourra donc faire un test avec mes collègues dès mardi à 13h pour établir que tout se déroule comme prévu.
# 21 novembre 2024
Je sens que le projet avance sur ses rails. Ce matin, j'ai voulu faire un brin de développement, mais je n'ai pas trouvé grand-chose à peaufiner. Cela me semble être une bonne nouvelle, car nous pourrons commencer à avancer de manière plus synchronisée.
Nous commençons à accumuler les personnages et les interactions, ajoutant du temps de jeu. Il faudra que j'introduise une manière de tricher pour pouvoir tester plus facilement chacune des étapes.

## Éclair et assombrissement
En réfléchissant au projet durant la semaine, j'ai réalisé que nous avions ignoré l'un de nos objectifs qui était de rendre la progression oppressive à chaque fois que Harker se rapproche de sa destinée. Je me suis dit que lorsqu'il se fait donner la tâche de trouver une propriété pour Dracula, on devrait ressentir un changement dans l'atmosphère.

J'ai donc créé un _GUI_ foncé, presque transparent que l'on peut modifier pour réduire la lumière. De même, j'ai installé un _flash_ dans la fenêtre du bureau et scripté une scène pour attirer l'attention du ou de la joueuse sur le changement. Je n'ai pas très bien testé le contenu ajouté, on pourra voir si c'est remarquable ou au moins intéressant lorsqu'on en sera à une version complète.

## Ticket de train
J'ai créé une interface permettant de choisir le ticket de train que l'on veut. Vu les efforts qu'on a mis à garder le jeu au plus proche du roman et de la réalité possible, j'ai parcouru l'internet à la recherche des cédules de train Exeter-Londres de 1893, j'ai pu trouver celle de 1895, ce qui me semblait suffisamment proche. La distribution des heures m'a fait réaliser que le défi de temps était intéressant (Jonathan devra arriver au bon moment à la gare) pour arriver dès que possible à Londres. Je trouve que ce choix, même s'il a peu de conséquences, donne une illusion de contrôle aux joueur.se.s et les récompense d'avoir réussi les défis rapidement. Ça aura aussi une incidence intéressante sur le temps disponible à Londres (on doit avoir complété tous les défis liés à Carfax avant 16h, du moins c'est ce que j'ai scripté pour l'instant, il faudra mettre Mathieu dans le coup).

## Gare
Justin a complété une première version de la gare, ce qui me permet de contextualiser l'interface d'achat de ticket et de mettre en place le système pour prendre le train. Il reste toutefois Mina à intégrer, ainsi que leur conversation. Je pourrai y consacrer du temps cette semaine.