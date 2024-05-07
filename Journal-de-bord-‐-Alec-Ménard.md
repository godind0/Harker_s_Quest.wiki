Réflexions de design, intégration et programmation de Harker's Quest

# Séance 1 - vendredi 1er mars 2024

Premier jouer de travail sur Harker's Quest. Lors de la séance de travail d'aujourd'hui, Dann et moi avons fait deux choses. 
 
Premièrement, nous avons commencé par discuter de nos objectifs des prochaines semaines, « qu'est-ce qu'on veut faire au cours de ces 30 heures de travail ensemble? » Nous en avons convenu qu'il serait logique, vu mon expertise en accessibilité, de se concentrer principalement sur les problèmes existants pour rendre le jeu plus accessible / digeste pour les joueurs moins habitués au genre. Nous avons aussi convenu que s'il restait du temps, nous essayerions d'ajouter des éléments au jeu, ce qui, avec du recul, me semble assez ambitieux.   
 
La deuxièmement, j'ai joué au jeu en donnant des commentaires pendant que Dann prenait des notes. Sur nos trois heures, j'ai joué au jeu pendant 2 heures 50 minutes, environ. Le jeu a crash une seule foi, mais j'ai pu reprendre où j'en étais avec un code de _debugging_. 
 
Lors de ma séance de jeu, j'ai donné mes impressions ainsi que plusieurs commentaires sur le jeu. N'étais pas un avide joueur de Text-Based Adventure Games, mes commentaires orbitaient principalement sur ma compréhension (ou plutôt, ma non-compréhension) du jeu ainsi que sur la clarté des objectifs à réaliser. Voici quelques-uns de mes commentaires.

## Commentaires Principaux

1. Pas facile de savoir quels mots utiliser.
2. Peut devenir redondant de toujours devoir taper.
3. Ce n'est pas facile de savoir avec quoi on peut et ne peut pas interagir.
4. Ce n'est pas clair ce qu'on _highlight_ dans les menus. 
5. On se fait donner une quantité très grande d'information et ce n'est pas toujours facile de savoir ce qui est pertinent ou non.  
6. Le temps qui défile continuellement peut s'avérer problématique pour certains joueurs.
7. En ce moment, ce n'est pas toujours facile de savoir si les _prompts_ fonctionnent ou échouent.

## Solutions Proposées

1. Offrir un lexique de mot utilisable.
2. Offrir une banque de mot cliquable pour permettre de jouer uniquement avec la souris.
3. Ajouter un _feature_ qui permet de _greyout_ l'écran, mais de garder tous les objets interactifs en couleur. (Proposé avant d'avoir utilisé la fonction 'Show Hints')
4. Peut-être, ajouter une flèche ou un effet sur l'option actuellement sélectionné.
5. Ajouter un feature qui souligne / change la couleur des mots pertinents dans les phrases pour savoir ensuite quoi entrer dans les _prompts_ . Ajouter un genre de _To-Do List_ plus détaillé dans les notes de Harker
6. Offrir un _feature_ qui empêche le temps d'avancer dans le jeu pour éviter de stresser certains joueurs ou de créer une forme de « FOMO » ( _Fear of missing out_ ).
7. Ajouter un son spécifique lorsque le joueur réussit un défi, un puzzle, on entre un _prompt_ qui fonctionne.

## Conclusion

Suite à cette première séance, je suis très excité de travailler sur ce projet, mais cela vient aussi avec certaines « inquiétudes ». En effet, comme mentionné plus haut, j'ai très peu de connaissance sur le genre du text-based adventure game. Pour cette raison, je suis mitigé entre « j'ai un peu peur que mes commentaires déforment la forme / la nature du genre » et « je veux aider à rendre le jeu plus accessible / plus clair à un public plus large et/ou à des joueurs qui sont potentiellement en situation de handicap ».
 
Cela étant dit, je suis convaincu qu'ensemble, nous serons en mesure de rendre l'expérience plus claire et plus fluide pour les joueurs souhaitant s'y aventurer. 

# Séance 2 - vendredi 8 mars 2024

Ce matin, Dann et moi avons commencé par faire un retour rapide sur la dernière séance pour en faire ressortir les tâches et nous les attitrer. La tâche m'ayant été attitrée en premier est celle du design de l'interface de construction de 'parse command'. Nous en avons aussi profité pour m'ajouter au Git et créer un _board_ Miro. 
 
## Un peu de contexte
 
L'un des problèmes soulevés à la dernière séance était qu'il n'était pas toujours facile de savoir quoi écrire dans le 'parse command' (la boîte de texte où le joueur doit taper un verbe et un mot dans le but de performer des actions). Qu'il s'agisse de trouver le bon verbe à employer ou le nom exact de l'objet à utiliser (parfois, les deux), le joueur pouvait être sur la bonne piste, mais ne pas être en mesure de progresser puisqu'il n'employait pas la bonne combinaison de mot et de verbe. Dans sa forme actuelle, le jeu contient une liste de verbe et une option permettant de voir le nom des objets se trouvant sous le curseur (les _hints_ ). Cela dit, la liste de verbe et les _hints_ se trouvent tous deux dans le menu du jeu, ce qui, selon moi, n'est pas très intuitif.  Face à ce problème, l'une des solutions que j'ai proposées à la séance précédente était d'ajouter des boutons contenant des mots et des verbes au-dessus de la boîte de la boîte de texte. Dans ce concept très _high level_ , l'idée était que le joueur pourrait cliquer les mots à la place de les taper. Selon moi, ce concept avait plusieurs avantages:
 
•	Faciliter l'entrée de commandes répétitives (puzzle de propriété);
•	Atténuer les potentielles frustrations liées au fait de ne pas trouver la bonne combinaison de mots à employer; 
•	Permettre aux joueurs avec moins de dextérité / motricité fine de cliquer les mots plutôt que de devoir les taper (accessibilité).
 
Pour faire écho à mon entrée de la dernière séance, je ne suis pas familier avec ce genre de jeux. Donc, face à cette tâche, je n'étais pas certain de savoir comment bien désigner un système de la sorte. Je ne me sentais pas assez outillé. C'était très important pour moi de ne pas dénaturer la jouabilité, le _game feel_ et les types de plaisirs intrinsèques du genre. Après tout, le jeu reste un jeu d'aventure, de puzzle et de texte. Certaines de ces mécaniques plus « rustiques » (si je peux me permettre) font partie de son charme et sont à la base du genre. 
 
C'est pour ces raisons que j'ai commencé la séance d'aujourd'hui par de l'exploration. Je voulais mieux comprendre le genre, identifier les types de plaisirs qui en émanent ainsi que me familiariser avec ses interfaces. 
 
## Explorations
 
Mon exploration était assez simple. J'ai consulté les sections ' _Text-based_ ' et ' _Point and click_ ' de Steam et ai arpenté deux thread Reddit, sur les genres respectifs. En deux heures, j'ai récolté des inspirations pour des interfaces, visionné quelques vidéos de gameplay et ai même joué rapidement à quelques jeux à même mon navigateur. Voici les notions que j'ai tirées de ces explorations:
 
•	Interface de jeu - Il existe autant d'interfaces que de jeux. Logiquement, les interfaces sont toujours adaptées aux objectifs du jeu. Ex. Les jeux plus _texted-based_ sont plus épurés. Les jeux d'énigmes textuelles et d'aventure point and click proposent généralement une liste de réponses pré-écrites. Les jeux uniquement point and click ont des interfaces très ' _juicy_ ' (le curseur change selon l'action qu'un objet propose, chaque objet à son propre son, etc.). 
•	Types de plaisir - lors de cette courte exploration, les principaux types de plaisir que j'ai identifié sont : la résolution d'énigme / de puzzle, la découverte d'objets importants, la création des phrases (taper les commandes), le _game feel_ de cliquer à l'écran (le ' _juice_ '), trouver les bons mots à employer (Fiero) et prendre les bonnes décisions et/ou voir que nos décisions ont de l'impact. 
 
J'ai tout de suite voulu appliquer ces notions à Harker's Quest. La première chose que je me suis demandée, c'est quels étaient les types de plaisir de Harker's Quest. En répondant à cette question, je me suis rendu compte qu'en raison du genre et de son thème, le jeu proposait des types de plaisirs propre au genre ainsi que propre à lui. Selon moi, ce qui est plaisant de Harker's Quest et qui renvoi au genre est le faire de trouver des objets importants, la création des phrases (taper les commandes) et trouver les bons mots (Fiero). Le jeu comporte un autre type de plaisir, celui d'accomplir des tâches prescrites (principe de la To-Do List). J'imagine que c'est un plaisir qui existe dans d'autres jeux du genre, mais je pense ne pas l'avoir souligné en raison de ma courte exploration.
 
Donc, suite à cette exploration et après avoir identifié les types de plaisir de Harker's Quest, je me sentais mieux outillé pour désigner un système et l'interface de 'parse command'.
 
## Harker's Quest : Interface et 'parse command'  
 
Comme mentionné plus haut, je ne voulais pas désigner un système qui allait déroger du genre ou qui allait entrer en conflit avec la direction artistique du jeu. Je voulais quelque chose de simple, élégant et qui fonctionnait avec ce qui avait déjà été mis en place. J'ai donc travaillé sur trois versions. 
 
### Versions 1 & 2
 
Le système de verbe et de _hints_ existe déjà, mais je ne les trouve pas très intuitifs à utiliser. Afin de les rendre plus accessibles, j'ai pensé ajouter trois boutons se situant juste au-dessus de la boîte de commande et visible uniquement lorsqu'elle est ouverte, soit 'Verb', 'Objects' et 'Clear Command'. Lorsque le joueur appuie sur le bouton 'Verb', un menu s'ouvre, contant tous les verbes utilisables. Si le joueur appuie sur l'un des verbes, il est ajouté à la boîte de commande. Quant à lui, le bouton 'Objects' fonctionne sensiblement de la même façon. La seule différence, c’est qu’initialement, le menu est vide. Lorsque le joueur passe son curseur sur un objet interactif, ce dernier est ajouté au menu des objets. De cette façon, le joueur doit encore chercher quels objets sont interactifs dans la scène. Lorsqu'ils sont ajoutés au menu des objets, cela confirme au joueur que X ou Y objet est bel et bien interactif et qu'il peut être utilisé dans une commande. Finalement, le bouton 'Clear Command' permet d'effacer tous les mots de la boîte de commande. La seule différence entre les versions 1 & 2 est la largeur du menu. Le menu de la version 1 prend presque la largeur de la scène, alors que celui de la version 2 est beaucoup plus étroit. 
 
### Version 3
 
Pour la version 3, je voulais développer un concept un petit peu plus « fidèle » au jeu, en utilisant les mécaniques telles qu'elles existent actuellement. Dans cette version, la liste de verbe reste à la même place (dans le menu du jeu). La différence est que, si le joueur clique sur un verbe, la boîte de commande s'ouvre et le verbe s'y ajoute. Ensuite, dans cette version, le joueur peut utiliser la touche F4 du clavier pour stocker un objet dans sa mémoire vive. Lorsque la boîte de commande est ouverte, le joueur peut à nouveau appuyer sur la touche F4 pour coller le contenu de sa mémoire active à la boîte de commande. 

Finalement, pour faire un petit rappel, le 'parse command' est une option bonus. Elle n'est pas activée par défaut. Elle existe pour les joueurs qui veulent ajuster l'expérience de jeu selon leurs préférences. De cette façon, l'expérience initiale reste celle du _Text-Based Adventure Game_ classique.  
 
## Conclusion

À la fin de la séance, Dann et moi avons fait un retour rapide sur ce que nous avons fait. Je lui ai présenté mes maquettes d'interface du 'parse command' et il m'a dit qu'il préférait la version 2, avec les menus plus étroits. C'est sur cette version que nous continuerons à travailler à la prochaine séance, à moins d'un changement de dernière minute. À voir.

# Séance 3 - vendredi 15 mars 2024
  
Donc, aujourd'hui, j'étais chargé de travailler sur le système d'objectif / To-Do list / diary du jeu. L'un des problèmes que j'ai remarqué lors de mon premier playthrough, c'était que le jeu ne garde pas automatiquement la progression du joueur. La mécanique de Note permet au joueur de noter les éléments importants, mais ces notes ne sont pas organisées de manières cohérentes et il devient facile de si perdre. Aussi, avant de quitter Exerter, Mr. Hawkins donne énormément d'indications importantes au joueur, informations qui doivent être suivies à la lettre, sans quoi, le joueur risque de perdre la partie. Ceci dit, lorsque le joueur Note ces informations, la note n'est vraiment pas assez exhaustive. C'est suite à la difficulté que j'ai eu à me rappeler de tout ce dont j'avais besoin de faire dans mon premier playthrough (avec la précieuse aide de Dann), que j'ai proposé de désigner un système d'objectif plus clair. C'est donc ce sur quoi je me suis lancé. 
 
## Dur réveil
 
Alors, ce matin, j'avais un peu les deux yeux dans le même trou. En m'assoyant devant mon ticket « Désigner le système d'objectif », je ne savais pas vraiment par où commencer. Donc, la première chose que j'ai faite, c'est vraiment partir de la base. J'ai ouvert mon Miro et j'ai commencé à me prendre des notes rapides sur les intentions de design du système: 
 
* Liste
* Diégétique
* Suivre la progression
* Keep it short
* Qui? Quoi? Quand?
* Qui? Verbe / Action. Sujet. Heure
 
Je me suis ensuite tourné vers les deux livres principaux du jeu, le 'Notebook' et le 'Diary'. En discutant avec Dann, on s'était dit qu'on voulait que les objectifs soient diégétiques, inspiré de la façon dont Dracula est raconté (à travers les entrées journalistiques de Jonathan Harker). Avec du recul, ça m'a définitivement porté à confusion. J'ai commencé à me questionner sur comment on pouvait transformer le 'Diary' en espèce de liste d'objectif qui se mettrait à jour automatiquement. J'ai fait des maquettes de UI montrant les deux livres présents en bas de l'écran. Je me suis même demandé comment on pouvait les différencier sans utiliser simplement la couleur, par souci d'accessibilité. J'étais rendu assez loin dans la réflexion visuel, mais je ne m'étais même pas penché sur « Est-ce que mon idée fonctionne? » 
 
Entre deux ALT-TAB de Photoshop, j'ai eu une fraction de seconde de awarness et je me suis dit (je l'ai même noté au Miro) « Est-ce que ça ne porte pas à confusion d'avoir un Notebook et un Diary, mais de noter mes objectifs dans le Diary? Rendu là, à quoi sert le Notebook? » C'est là que j'ai réalisé que j'avais complètement perdu de vu mon objectif. J'ai assumé que mon idée fonctionnait sans trop me poser de question et j'ai complètement tunnel vision. Mais bon, ce sont des choses qui arrivent. 
 
## Une heure dans le vide
 
Après avoir réalisé que je travaillais dans le vide depuis une heure, j'ai partagé l'état des choses avec Dann. J'épargne la discussion, mais en parlant, on a commencé à se demander si on n’était pas en train de désigner un immense système juste parce j'avais eu de la misère à me souvenir des indications à un seul moment dans le jeu. C'était une question totalement valide et à laquelle je ne m'étais pas vraiment arrête: « est-ce qu'on a vraiment besoin d'un système d'objectifs? Et si oui, pourquoi? » Suite à notre discussion, j'ai décidé de me replonger dans le jeu pour identifier les moments où je sentais que je manquais d'indication ou d'orientation. 
 
## Playthrough 2 - Mécanique Note et fréquence d'utilisation
 
Ce nouveau playthrough m'a vraiment aidé à comprendre la façon dont les notes et les objectifs devraient fonctionner. La proposition sur laquelle je travaillais jusqu'à maintenant rendait la mécanique de Note totalement obsolète, ce qui dénaturait le core du jeu. Le système tel qu'il est présentement fonctionne relativement bien. Son seul défaut, c'est qu'il n'est pas intuitif à naviguer et que les notes ne sont pas assez exhaustives. Aussi, outre le moment où Mr. Hawkins nous donne une liste d'épicerie d'objectif, le reste des choses que le joueur a à faire sont assez faciles à gérer. L'intuition de Dann était donc correcte, désigner un système d'objectif from the ground up, ça aurait définitivement été overkill. J'ai joué au jeu jusqu'à la fin de la séance, en note mes impressions ainsi que toutes les idées qui me passaient par la tête pour ajuster le système de note et la jouabilité en général. 
 
## Nouvelles propositions
 
Une vingtaine de minutes avant la fin de notre séance de travail, Dann et moi avons fait un retour sur ce sur quoi nous avions travaillé. C'est là que je lui ai partagé mes nouvelles impressions sur le système d'objectifs, confirmé ses intuitions et présenté quelques pistes de solutions, que voici:
 
### Tutoriel
 
Premièrement, le Text-Based Adventure c'est un genre de jeu assez niche et qui, selon-moi, est un peu victime de lui-même. En effet, de nos jours, les expériences de jeu sont généralement très claires. On dit au joueur quoi faire, où, quand et presque comment. Le Text-Based Adventure c'est tout l'inverse, et c'est totalement correct! C'est le genre qui le demande et la raison pour laquelle on y joue. Ceci dit, ce n'est pas du tout intuitif pour des joueurs qui n'auraient jamais joué, ou très peu, à ce genre de jeu (aka moi à la séance 1). Donc, l'une de mes premières propositions est d'ajouter quelques éléments de tutoriel au flat de Harker pour familiariser les joueurs avec la façon dont ce genre de jeu fonctionne. Ce serait des éléments très simples et qui iraient dans l'esprit de l'histoire et du jeu. J'ai proposé de:
 
* Inverser le notebook et le livre de procédure de place. Mettre le notebook dans le flat et le livre de procédure à l’office.
* Le notebook pourrait agir comme sorte de tutoriel. Ex.: Quand le joueur le prend, il y a déjà une note qui lit: "Bring legal papers to the office". 
* Quand Harker prend les notes dans son secretary, il se dit à voix haute "I should remember to classify and sign those before I hand them in." La note update pour "Classify and sign the contracts" dans son notebook.
* Si le joueur quitte sans se raser, Harker pourrait dire "I almost forgot to shave, I've got to be more observant" pour indiquer au joueur que l'environnement « raconte » ce qu'il y a à faire. 
 
L'idée, c'est de trouver des façons élégantes de faire en sorte que le joueur se dise  « Ah, OK. C'est comme ça que ça fonctionne! »
 
### Système de note et d'objectifs
 
Ensuite, comme je viens de mentionner, je pense que le système de note fonctionne bien, mais qu'il n'est pas intuitif. Il permet de noter les informations importantes, certes, mais ne permet pas au joueur de garder une liste d'objectifs clairs ou de garder des traces de sa progression. Afin d'ajuster le système de note pour le faire évoluer vers un système plus clair, j'ai proposé de :  
 
* Ajuster le système de notes pour que les notes qui sont connectées s'ajoutent les unes aux autres. Ex. Dans la minigame pour trouver les sellers, le joueur note " [B] Greene : They want a property in Exerter'S West sector, aged between 5 and 25 years old." Lorsqu'il note les sellers du Western Exerter, cette nouvelle note devrait s'ajouter à l'ancienne. Ex. [B] Greene : They want a property in Exerter'S West sector, aged between 5 and 25 years old. The sellers in Western Exerter are Bernal, Drake, Norman.
* Hawkins donne beaucoup d'indications très importantes au joueur. Après ses indications Hawkins devrait dire "You should note that" ou Harker devrait dire "I should note that". 
* Si le joueur vient pour partir avant d'avoir noté, Harker devrait dire "Do I really want to leave without taking note of Harkin's instructions?"
* Ce que Harker se dit à voix haute, ça devrait être noté automatiquement (Ex.: oh, I should remember so doing these contracts. I have a meeting with Mina at 11). Le joueur ne devrait pas pouvoir oublier quelque chose que le personnage qu'il joue sait. Cependant, tout ce qui est dit à Harker devrait être noté (Ex. Mina qui lui dit quoi mettre dans son trunk. Les indications de Mr. Hawkins pour les photos, l'itinéraire, etc.).
* Il faudrait que les notes comprennent une section Completed où les notes complétées (objectifs atteints) sont automatiquement envoyées. Ex. Lorsque le joueur met tout ce qu'il a à mettre dans sa valise, la note devrait être envoyée à la section completed et la dernière phrase devrait lire "I packed everything that I need for my trip."
 
## Conclusion

Dann semble avoir trouvé que c'était de bonnes idées. Évidemment, elles vont demander d'être raffinées. Ceci dit, je suis bien content d'avoir réussi à rectifier le tir dans mon design. Ne sachant pas trop quoi faire en début de séance, je pense que je me suis accroché à la première idée qui me semblait avoir du sens. Je suis content d'avoir eu la seconde de recule qui m'a permis de questionner mon travail, de le partager avec Dann et de me réaligner pour finalement proposer quelque chose qui, en ce moment, me semble faire beaucoup plus de sens que ma proposition initiale. Les seules victimes sont mes maquettes Photoshop, mais elles vont s'en remettre. 

# Séance 4 - vendredi 22 mars 2024
 
Nous avons commencé la séance un peu plus tard ce matin. Dann devait régler des choses de son côté. Je savais que j'allais travailler sur des flowcharts aujourd'hui. Ça faisait longtemps que je n'en avais pas fait, donc je me suis rafraîchi la mémoire en googlant des flowcharts de différentes choses (jeux, work flow, etc.). Je m'apprêtais à commencer la flowchart des interactions, qui me permettrait ensuite de travailler sur la rétroaction sonore, quand Dann est arrivé.
 
## Retour sur la dernière séance et gestion des objectifs
 
La première chose que nous avons faite, c'est un retour rapide sur la dernière séance. Je voulais principalement savoir ce dont Dann avait besoin pour commencer à ajuster le système de notes en fonction de ce sur quoi nous nous étions entendus la dernière fois. Il m'a dit que ce qui serait le plus utile pour faciliter l'implémentation, ce serait un flowchart qui démontre bien comment le jeu devrait gérer les objectifs. Mon petit échauffement de matinée s'est avéré plus pertinent que prévu. Je me suis donc mis au travail. 
 
## Flowchart des objectifs
 
J'ai commencé par des itérations papier pour pouvoir griffonner facilement et rapidement. Ça m'a pris quelques essaies, mais j'ai fini par arriver à une flowchart qui représentait bien la boucle de décisions d'un joueur, la façon dont les objectifs (les notes) devraient être ajustés en fonction des décisions et le tout construit sur une logique programmable. J'ai ensuite reproduit ma flowchart papier dans le board Miro. J'ai rapidement réalisé qu'il manquait le système qui permettait de reconnaître une tâche comme étant 'complétée'. J'ai essayé de les ajouter à ma chart initiale pendant quelques minutes, mais sans succès. Au lieu de me casser la tête à essayer de recommencer ma charte, j'en ai simplement fait une autre, tout aussi efficace. Ça m'a sauvé beaucoup de temps. 
 
### Les flowcharts

INSERT IMAGES
 
J'ai présenté les charts à Dann et il trouvait que ç’avait beaucoup de sens. Le seul problème, c'est que mes chartes ne comprenaient pas la possibilité qu'un joueur manque la première note (parent note) d'une liste de note. La question était donc : si je n'ai pas la parent note, où est-ce que j'ajoute les notes subséquentes? Ceci dit, nous avons rapidement réalisé que la seule note où cela pouvait vraiment devenir problématique c'était la liste de Hawkin's. Pour cette partie de l'histoire, nous en avons conclu que si le joueur ne la prenait pas en note, Harker l'en avertirait avant de quitter le Office. Si après s'être fait avertir le joueur ne note toujours pas la liste, Dann et moi avons assumé que a deviendrait son problème. Il n'aura pas l'opportunité de reprendre cette note, mais il en existe d'autres en sein du jeu qui peuvent quand même aider à retrouver partiellement son chemin. 
 
## Recensement des objectifs et les notes qui en découlent
 
Suite à cette discussion, Dann m'a dit qu'il serait en mesure d'ajuster le système de note, mais qu'il aurait besoin des informations des objectifs pour entrer dans le système. Il m'a donc taché d'identifier les différents objectifs du jeu (les questlines) et de rédiger la façon dont les notes devraient être rédigées lorsque le joueur note les différentes étapes. Pour ce faire, j'ai rejoué au jeu en commençant à noter les objectifs et la façon dont ils devraient être notés par Harker au fil de l'histoire. 
 
## Fin de la séance
 
Nous avons du mettre fin à la séance un peu plus tôt que prévu parce que Dann avait des obligations. De mon côté, j'ai utilisé les vingt minutes restantes pour compléter la section du jeu où j'étais rendu. 
 
## Conclusion
 
Suite à la séance d'aujourd'hui, je réalise que ma nouvelle tache risque d'être assez chronophage. Cela étant dit, je crois que ces nouvelles fonctionnalités vont grandement améliorer l'expérience du jeu, ce qui est la raison principale de ma participation à ce projet. J'imagine que la prochaine semaine sera entièrement consacrée à l'identification des divers objectifs et à la rédaction des notes qui y sont associées. 

# Séance 5 - vendredi 5 avril 2024
 
Ce matin, Dann et moi avons commencé la séance en discutant des quelques idées qu'il avait eues et qu'il souhaite ajouter au jeu dans les mois à venir. Il était question d'ajouter l'hôtel (le Hummums) ainsi que quelques quêtes pour boucler l'intrigue du jeu. Après cette rapide discussion, j'ai continué ce sur quoi je travaillais à la dernière séance, la gestion des objectifs et des notes. 
 
## From objectives to questlines
 
Donc, à la dernière séance, j'avais réfléchi à une façon de rendre les objectifs du jeu plus clair, en modifiant la façon dont les notes allaient être ajoutées au notebook. Ayant déjà réfléchi sur le système, je devais maintenant identifier et cartographier les différents objectifs du jeu pour que Dan puisse ajouter le contenu au système de quête. J'ai commencé par me faire un Google Sheet avec la liste des objectifs que je connaissais (inspirée d'une liste fournie par Dann). J'ai aussi pris la décision d'utiliser officiellement le mot quête au lieu d'objectif, simplement parce que je trouve le tout moins mélangeant. Donc, dans mon tableau, chaque quête a un nom, une action qui la débute, ainsi que la note initiale qui s'inscrit au notebook lorsqu'elle est entamée. Ensuite, j'indique quelles actions doivent être portées par le joueur pour la faire progresser ainsi que la mise à jour de la note suite à l'action. Ma séance d'aujourd'hui s'est donc principalement résumée à jouer au jeu pour remplir le tableau des quêtes. 
 
Après quelques heures de travail, j'ai présenté ce que j'avais de fait à Dann. Il a trouvé que le tableau était une excellente idée, mais que dans son état actuel, il serait peut-être compliqué d'intégrer ces informations au système de quête. Afin de lui faciliter la tâche, nous avons  discuté de la façon dont les quêtes allaient être intégrées au système et avons développé un protocole très simple. Nous avons ajouté les colones "Quest Number" et "Part Number" au tableau. Maintenant, chaque quête à son numéro (qui indique sa position dans le jeu) et chacune d'entre elles est décortiquée en partie. Puisque les quêtes progressent et les notes se mettent à jour en fonction des actions du jour, il est maintenant  plus facile de comprendre quelle action mène à quelle quest state. Ainsi, le moment venu, l'intégration au jeu devrait se faire avec aisance. 
 
## Quelques notes supplémentaires
 
Puisque ma séance s'est principalement résumée à jouer au jeu et remplir le tableau, j'ajoute ici quelques commentaires supplémentaires.
 
J'ai eu la chance de jouer sur la dernière version du jeu. Au cours de la séance, j'ai noté les bogues que j'ai rencontrés et je les ai partagés avec Dann. Somme toute, les fonctionnalités que Dann a ajoutées fonctionnent bien et selon moi, aident beaucoup à clarifier le jeu.   
 
Au début de la séance, Dann m'a demandé mon avis sur la façon dont les notes devraient être organisées. Ça peut sembler comme quelque chose de banal, mais dans le contexte du jeu, il y a quelques éléments à prendre en compte. Premièrement, pour la clarté du jeu, je pense que les notes devraient être en ordre chronologique. Ensuite, si on suit une logique diégétique, quand on prend des notes dans un carnet, on les écrit de haut en bas de la page / de la feuille. Nous avons décidé de faire en sorte que, lorsqu'on ouvre le notebook, la note sélectionnée est la dernière note entrée au journal, soit la celle du bas. Cette décision. Je suis encore un peu à cheval sur cette décision parce que c'est un peu hors du commun pour un jeu de faire cela. Nous avons eu cette idée pour éviter que les joueurs aient à défiler toute la liste de notes à chaque fois qu'ils voulaient consulter la dernière entrée. Je pense que c'est une décision qui va devoir passer le test des utilisateurs et du gamefeel. Finalement, nous avons aussi décidé d'ajouter un point d'exclamation (!) dans le titre de nouvelles notes ou des notes qui ont été mises à jour, pour indiquer au joueur que ces notes sont nouvelles ou contiennent des nouveautés. 
 
## Conclusion
 
Un journal réflectif un peu plus court cette semaine. Il n'y a pas eu beaucoup de design ou de discussion aujourd'hui. C'était plus du travail « de moine ». 

# Séance 6 - vendredi 12 avril 2024
 
Lors de la séance d'aujourd'hui, j'ai continué à travailler sur ce que j'avais entamé la semaine passée, soit remplir le google sheet des quêtes. 
 
## Gameplay and writing
 
Ce journal réflectif s'annonce assez court. En effet, la séance d'aujourd'hui était très monotone. J'ai consacré la majorité de la séance à jouer au jeu et à décortiquer les différents objectifs qui sont présentés au joueur afin de les transformer en quêtes. Cela étant dit, deux éléments ont tout de même suscité une forme certaine réflexion de ma part.
 
Je vais appeler ce premier élément les « IF cases » des quêtes. Donc, en jouant au jeu, j'ai réalisé que certaines quêtes présentaient la possibilité d'être progressé de différentes façons. Par exemple, pour envoyer un télégramme à Wintringham, le joueur doit se rappeler son nom. Il peut soit le noter à partir du panneau se trouvant devant la propriété, soit faire une courte quête pour le cocher qui lui rappellera le nom. Cette situation permettrait de modifier le texte de la quête en fonction de comment le joueur se rappelle du nom (note ou quête du cocher). En discutant avec Dann, on en est rapidement venu à la conclusion que ça demandait énormément de travail pour une simple ligne de flavor text dans la quête. On a donc décidé de ne pas faire de « IF case » pour les quêtes. S'il y a plus d'une façon de progresser une même quête, le texte des quêtes restera le même dans tous les cas. 
 
Le deuxième élément ayant suscité mon attention est que, à quelques reprises dans le jeu, Harker dit des choses à voix hautes. Logiquement, je me suis dit que si Harker le dit, c'est que lui s'en souvient, et je ne crois pas que le joueur devrait pouvoir avoir la possibilité d'oublier quelque chose que le personnage qu'il incarne se souvient. Donc, je pense que ces indications devraient être ajoutées aux notes ou aux quêtes automatiquement. C'est une piste de réflexion que je poursuivrai à la prochaine séance.
 
## Conclusion
 
Une autre entrée de journal assez courte. Ce genre de travail est assez répétitif et n'évoque pas autant de réflexion et de remise en question que les phases plus idéatrices. Sinon, les quelques « problèmes » (ce ne sont pas réellement des problèmes) qui évoquent une forme de questionnement ou de réflexion se redoutent tellement rapidement qu'ils ne marquent pas forcément. 

# Séance 7 - vendredi 19 avril 2024
 
La rencontre d'aujourd'hui a commencé très rapidement suite à une question de ma part concernant le tableau des quêtes que j'avais (presque) terminé de remplir à la dernière séance. 
 
## Le système de quête. Comment ça fonctionne déjà? 
 
Donc, avant de commencer à travailler sur mon merveilleux tableau, Dann a pris le temps de me réexpliquer le fonctionnement du système de quête. Sans entrer dans trop de détail (et risquer de me perdre dans mes explications), chaque quête prend la forme d'une note. Chaque note est divisée en bloc de texte numéroté en commençant par ) (0, 1, 2, 3, 4, etc.). Chacun de ces blocs peut être modifié en fonction des actions du joueur ou du game state. Chaque itération de bloc est aussi numérotée en commençant par le 0. Un bloc de texte est donc numéroté de deux chiffres, soit la position du bloc et son itération (ex. 0_0, 0_1, 1_2, etc.). Je sais que ça ne fait surement pas de sens à l'écrit, donc voici un exemple qui je pense devrait clarifier (sinon, j'aurai essayé). Lorsqu’une nouvelle quête est reçue, le premier bloc de texte est le 0_0. Le premier "0" signifie que c'est le premier bloc et le deuxième que c'est la première itération de ce bloc. Si une action vient modifier ce bloc de texte, le suivant est numéroté 0_1 (premier bloc de texte, deuxième itération). Si une nouvelle action vient ajouter un bloc de texte sous le premier, ce nouveau bloc est numéroté 1_0. Comme pour le premier bloc, si une action vient modifier ce nouveau bloc, le suivant devient 1_1. En espérant que tout ceci aille du sens. 
 
## Passer le tableau au peigne fin.
 
Après les explications de Dann, nous avons repassé le tableau des quêtes ensemble. Je voulais m'assurer de n'avoir rien oublié. L'un des premiers éléments qui sont ressortis lorsque nous repassions par-dessus les quêtes est qu'il est possible que certains joueurs soient confus quand ils arrivent à Carfax. En effet, la tâche que donne M. Hawkins à Harker est de prendre des photos de la propriété à Purfleet. Même si Harker insinue que la propriété semble parfaite, je me souviens moi-même m'être dit « qu'est-ce que je fais ici? Je dois aller prendre les photos à Purfleet ». Dann était d'accord que cela pouvait porter les joueurs à confusion et nous avons décidé d'ajouter des indications plus claires dans le journal de quête pour cette raison.
 
Un autre élément qui semblait problématique était à quête de Mr Hawkins. Initialement, j'avais rédigé un seul bloc de texte qui évoluait au fil de la quête. Le problème, c'est que pour que cela fonctionne, le joueur devait absolument suivre les étapes dans un l'ordre logique de la quête. De cette façon, si un joueur ne suivait pas le « bon » ordre, les notes de quêtes risquaient d'indiquer des choses que le joueur n'avait pas encore faites, ou à l'inverse, d'afficher un objectif que le joueur aurait déjà complété comme incomplet. Pour remédier à la situation, j'ai décidé de diviser toutes les étapes de la quête en bloc individuel (0_0, 1_0, 2_0, etc.) et de mettre à jour les blocs individuellement lorsque le joueur complétait X ou Y action. 
 
Le dernier élément dont nous avons discuté était de l'impact du dialogue interne de Harker sur les quêtes. Comme je l'ai mentionné dans ma précédente entrée de journal, je ne crois pas que le joueur devrait pouvoir oublier quelque chose dont le personnage qu'il incarne se souvient. Donc, pour toutes les instances où Harker disait quelque chose d'important à « voix haute », j'ai ajouté ces indices aux quêtes. Par exemple, après avoir pris les photos à Carfax, Harker dit quelque chose du genre "I should find who the seller is and send them a telegram". Puisque Harker se parle à lui-même et qu'il devrait s'en rappeler, j'ai ajusté la quête du télégramme et ajouté le bloc 1_0 : "I should find out who the seller is and send them a telegram."
 
## Conclusion
 
Travailler sur le tableau de quête ne me donne pas l'impression de faire beaucoup de progrès puisque le travail est assez monotone et répétitif. Cela étant dit, je pense que la séance d'aujourd'hui était très productive. Dann et moi avons cimenté le fonctionnement du système ainsi que sa nomenclature pour faciliter son intégration. Il me reste quelques quêtes à terminer. Je les terminerai à la prochaine séance.

# Séance 8 - vendredi 26 avril 2024
 
Aujourd'hui, ma mission était de terminer le tableau des quêtes pour. 
 
## Tableau de quêtes, we meet again
 
Je me suis rapidement rendu compte que l'une des choses qui manquaient aux quêtes était une certaine uniformité. En effet, jusqu'à maintenant, la grande majorité des quêtes était écrite, mais elles ne suivaient pas toutes la même forme. Certaines étaient plus détaillées, d'autres plus cryptiques, etc. J'ai donc voulu les uniformiser pour créer une certaine cohésion. Donc, ce que je me suis dit, c'est que chaque quête devait suivre une progression logique dans ses étapes, elles devaient mentionner les éléments importants sans indiquer au joueur exactement quoi et comment faire et elles devaient toutes être claires et concises, puisque le notebook n'est pas très grand. J'ai donc repassé chacune des quêtes pour m'assurer que chaque bloc de texte répondait à ces critères. 
 
Aussi, un nouveau questionnement que j'avais par rapport aux quêtes était l'ordre des mises à jour des notes. Je me demandais comment construire les notes des quêtes pour les rendre les plus intuitives possibles à consulter. C'est quelque chose auquel je n'avais pas pensé lors des dernières séances, mais qui m'a frappé comme étant très important aujourd'hui. Je me suis donc demandé si les blocs de notes devaient s'ajouter les un à la suite des autres, de type "waterfall", ou chaque nouveau bloc de note devait s'ajouter tout en haut et s'empiler sur les précédents, comme un distributeur de PEZ (je n'ai pas trouvé d'autres exemples pour imager ce point)? Je me suis dit que ce qui était vraiment important, c'est que les notes puissent toujours rappeler au joueur ce qu'il fait et pourquoi il le fait. Dans cette optique, j'ai décidé d'y aller avec une formule relativement traditionnelle. Chaque bloque 0_0 (voir l'entrée précédente pour les explications sur le système de notes) deviendrait une description générale de la quête. Les blocs suivants (1_0, 2_0, etc.) serviraient à exposer les informations générales de la quête.
 
### Ex 1 
 
(0_0) - "In exchange for a procedure book, the receptionist wants me to bring her a photo of the rich and stern-looking man whose painting is a the British Museum." (Rappel au joueur que cette quête sert à obtenir un "procedure book")
 
(1_0) - "The museum has a painting of Count Vlad. He does look stern and rich." (Indique au joueur qu'il a trouvé la peinture, sans effacer le bloc 0_0)
 
Cela étant dit, les quêtes plus courtes et/ou plus simples pourraient simplement utiliser des itérations du bloc 0_0 (0_1, 0_2, etc.) pour éviter de surcharger les notes. 
 
### Ex 2 
 
(0_0) - "I received a letter that is not mine. I better bring it to the telegram office." (Indique au joueur que cette quête est en lien avec la lettre qu'il a reçue)
 
(0_1) - "I brought the stray letter to the telegram operator. For some odd reason, he left me in charge of the telegram office. I guess I should stay near the receiver in case a message comes in." (Indique au joueur que cette quête est en lien avec la lettre qu'il a reçue ET indique l'état actuel de la quête)
 
J'ai donc renuméroté toutes les quêtes dans l'optique d'en uniformiser la forme.  
 
Au cours de cette séance, Dann et moi avons aussi eu une discussion sur une potentielle nouvelle mécanique. Dann a eu l'idée d'ajouter une mécanique de notes plus complètes, dans lequel le joueur pourrait noter un titre et y écrire comme dans un bloc-notes ordinaire. Selon lui (et je partage cette opinion), le fait de prendre des notes fait partie du player fantasy et ce serait intéressant de trouver une façon de pouvoir y pourvoir. Cela étant dit, nous ne sommes arrivés à rien de très concluant. Cette potentielle nouvelle mécanique, bien qu'intéressante, semble demander beaucoup de travail. C'est d'ailleurs ce qui nous a portés à se demander, après notre discussion, si ce n'était pas « trop de trouble » pour rien.
 
## Conclusion
 
Une autre semaine a travaillé sur le tableau de quête. Ceci dit, je pense avoir bouché tous les trous (ou du moins, ceux que je voyais). Je comprends mieux comment rédiger les quêtes, comment les garder simples, claires et comment enchainer les blocs de texte dans les notes sans les surcharger. Cependant, j'ai bien hâte de voir l'intégration en jeu et la façon dont le tout fonctionne. J'ai un bon pressentiment, mais le tout reste encore à tester.  

# Séance 9 - vendredi 3 mai 2024
 
Puisque cette séance était ma dernière, ma seule tâche était d'apporter les dernières modifications et ajustements au tableau de quêtes.
 
## Final boss : tableau de quêtes
 
Afin de terminer le tableau, j'ai rapidement joué à une version antérieure du jeu (parce que la version actuelle crache dans les archives) pour me permettre de rédiger les 3 dernières quêtes. Lors de cette séance, la seule question qu'il nous restait à répondre était par rapport aux trois quêtes des propriétés pour M. Hawkins. Pour expliquer très rapidement, ces quêtes demandent au joueur de trouver une propriété pour un acheteur. L'acheteur donne la zone et l'âge de la propriété qu'il souhaite acheter. Pour compléter la quête, le joueur doit consulter la bonne carte (Exeter ou London), noter les vendeurs se trouvant dans la bonne zone et chercher leur dossier dans le classeur. Le problème, c'est qu'il est tout à fait possible que le joueur ne regarde pas la bonne carte ou ne note pas la bonne zone. De la façon dont le système fonctionne actuellement, la note prise par le joueur (peu importe si elle est la bonne ou non) est ajoutée à la note de la quête. Cette situation (qui risque forcément d'arriver) peut générer beaucoup de confusion chez le joueur, voire même de la frustration. Pour remédier à la situation, Dann et moi en sommes venus à la conclusion qu'il faudrait avertir le joueur que la note n'est pas la bonne, en ajoutant un bloc de texte du genre "[note erronée prise par le joueur]. This doesn't look right." Dans le contexte du jeu, c'est un peu contrintuitif de diriger le joueur ainsi. Dans un jeu où on s'attend à ce que le joueur porte attention et prenne les bonnes choses en note, on pourrait avoir l'argument de « s'il fait une erreur, c'est son problème ». Cela étant dit, le plus important en tant de développeur de jeu, c'est de prioriser l'expérience et le plaisir du joueur, et non nos propres attentes envers lui. Aussi, c'est important de minimiser (même retiré si possible) toutes les instances où le joueur peut blâmer le jeu pour quelque chose (même ses propres erreurs). C'est donc pour ces raisons que nous avons pris la décision, dans ce cas précis, de diriger le joueur de façon un peu plus directe s'il advenait qu'il faisait une erreur lors de cette quête en particulier. 
 
Puisque c'était la dernière séance, je n'ai pas entamé autre chose après avoir terminé de remplir le tableau des quêtes. J'ai donc terminé plus tôt. 
 
## Réflexion sur le projet
 
Je me retrouve à rédiger ce journal à la suite de la séance. Je suis très content d'avoir eu la chance de participer au projet, mais une petite partie de moi aurait aimé pouvoir « en faire plus » ou apporter plus. C'est un drôle de sentiment, mais je pense que ça se ressent à travers les blagues visant le fameux tableau de quêtes qui parsèment mes dernières entrées journalistiques. Spécialement pour cette dernière entrée, je vais laisser le temps à la poussière de retomber et prendre un peu de recul. On se revoit dans quelques jours.
 
## 7 mai 2024
 
Bon, quelques jours se sont écoulés et j’ai eu le temps de réfléchir au projet. Je pense que travailler sur Harker's Quest était une excellente expérience qui démontre bien la nature du game design. Je m'explique. Initialement, Dann m'avait proposé de travailler sur le projet pour y apporter une nouvelle perspective et mes connaissances en accessibilité. Lors des premières séances, j'ai travaillé sur divers aspects du jeu et j'avais l'impression de progresser rapidement. J'ai découvert le jeu, Dann et moi avons brainstormé, nous avons souligné des problèmes et nous en avons réglé d'autres. Tout ce mouvement autour du game design est la raison principale pour laquelle j'en ai fait mon métier. C'est un travail itératif, effervescent et qui demande de la créativité. Bref, tout ce que j'aime. En toute transparence, ça faisait longtemps que j'en avais fait. Commencer à travailler sur le projet m'a rappelé à quel point j'aimais ce métier. 
 
Fast forward quelques séances plus tard et je me trouve à travailler sur le système de quête. Le système de quête est une immense partie du jeu. C'est ce qui accompagne le joueur tout au long de l'histoire et l'aide à accomplir les différentes tâches qui lui sont proposées. Ceci étant dit, le fait de ne pas avoir l'impression de progresser aussi rapidement m'a un peu bloqué dans mon élan. Je dis « avoir l'impression » parce que ma perception était biaisée par mes propres attentes envers mon travail. En réalité, je ne progressais pas moins que dans les premières séances, et mon travail n'était pas moins important. Au contraire, je pense que la construction de ce système de quête est la plus grosse contribution que j'aurais pu avoir sur ce projet. Ça a littéralement demandé à Dann d'ajuster tout un système pour pouvoir accommoder mon idée, qui au bout du compte, va rendre (je l'espère) le jeu plus accessible qu'il ne l'était, ce qui était mon but initial. 
 
En toute honnêteté, je pense être un designer assez selfaware. Ce que je veux dire, c'est que je sais que nous, les développeurs de jeux, avons tendance à tomber dans le piège de nos propres ambitions et de parfois vouloir travailler pour nous, et non pour le jeu. Ce que je trouve le plus intéressant de mon expérience sur Harker's Quest, c'est que je suis moi-même tombé dans ce piège. J'étais tellement excité de travailler sur un nouveau projet de jeu qu'à un moment, j'étais « déçu » de ne pas être à la hauteur de mes attentes, de ce que j'aurais aimé apporté et de la quantité de choses que j'aurais aimée apporté, alors que je travaillais sur ce qui est discutablement l'un des éléments les plus importants du jeu. Donc, lorsque je referai face à cette situation au cours de ma carrière, je sais que je vais devoir prendre un pas de recul et mettre mon égo de designer de côté. Ce qui est important, ce n'est pas ce que j'espère faire, c'est ce que j'apporte concrètement au projet sur lequel je travaille, et plus important encore, ce que j'apporte aux futurs joueurs.  
 
## Conclusion
 
Pour conclure, j'ai adoré travailler sur Harker's Quest. Le projet m'intéresse beaucoup, autant dans son contenu, dans sa forme et dans le sujet qu'il traite. Je suis très content d'avoir au l'opportunité d'y travailler et d'avoir eu cette épiphanie (le mot est un peu fort, mais on a rarement l'occasion de l'utiliser, donc j'en profite) suite à mes pratiques. C'est définitivement quelque chose auquel je risque de refaire face et je pense avoir un nouvel outil pour réussi à passer par-dessus. Finalement, Dann est une personne très agréable à travailler et à « bouncer » des idées avec. Je crois qu'ensemble, nous avons réussi à apporter le jeu un cran plus haut et j'ai très hâte de voir ce qu'il va en advenir.
 
### Sur ce, Alec out!



 

 

