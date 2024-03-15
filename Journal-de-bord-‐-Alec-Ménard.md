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

 

