# Slide 1 : Titre
# Slide 2 : Disclaimer
Opinion:
 * Je n'ai pas une opinion neutre sur les IA, comme vous, j'ai beaucoup à gagner ou a perdre selon l'évolution de cette technologie.
 * J'ai la croyance que la hype des IA est grandement exagérée pour des raisons économiques et politiques, et que si elles sont capable de faire plein de choses, elle ne sont pas si révolutionnaire que ça.
 * Je ne vous demande pas d'adhérer à ma vision des choses, quoi que je vais partager des éléments qui soutiennent cette thèse durant cette présentation. Je voulais cependant commencer par vous exposer mes biais. 

# Slide 3: Sommaire

Partie 1, la théorie
I. IA, Machine learning et réseaux de neurone
    a. Diagrame montrant la nommenclature
    b. Exemple d'IA qui n'est pas du machine learning (jeu vidéo)
    c. Exemple de Machine learning qui n'est pas de l'IA (algo évolutif)
    d. Exemple de RN avec un classifieur simple chat/chien + extension du principe aux LLM
    e. OPTIONNEL: Commment marche un transformer version ultra vulga

II. Entrainement, fine-tuning et tour par tour
    a. Comment marche l'entrainement de LLM
    b. Qu'est-ce que le fine-tuning et à quoi ça sert
    c. Comment passer d'un prédicteur de texte à un agent

III. Les limites spécifiques à l'approche par apprentissage
    a. La définition de ce qu'est une "bonne" IA est arbitraire: cf la Loss
    b. Garbage in / garbage out + Petit passage anti-théorie du complot, c'est pas si souvent que les IA sont biaisées, même Grok est assez de gauche en fait. (cf le fine-tuning)
    c. L'amplifications des préjugés de l'IA et l'effondrement des probabilités
    d. L'autorégression et ses limites: Difficulté à planifier, obliger de verbaliser, ne peux pas revenir en arrière > une erreur est catastrophique, il ne peut pas se corriger
    e. La tokénisation et ses limites: Impossibilité de compter le nombre de lettre ou de syllabes 
    f. Le texte et ses limites: difficulté en prononciation, en schématisation 3D (ex de Yann Lecun qui est très bien sur le pole nord). Tentatives de world-model
    g. Contexte, contexte, contexte. Les IA en manquent cruellement

Partie 2: L'IA au travail

I. Pourquoi tout le monde en parle ?
    a. Les figure de l'IA ont tous un intérêt financier (genre pourquoi on écoute le patron de Nvidia quand il dit que l'IA c'est l'avenir, on devrait prendre son avis et le jeter à la poubelle)
    b. Les patrons y voient un intérêt financier, car dans les sphère de l'IA c'est largement avoué que ça permet de diminuer le nombre d'employers.
    c. C'est très pratique pour les tâches chiantes, donc c'est facile à faire adopter.

II. En quoi l'IA est forte ? 
    a. Vaste connaissances encyclopédique et scolaire
    b. Vitesse de lecture et d'écriture incomparable à celle des humains. 

III. Dans quoi l'IA galère ?
    a. Style de réponse grandement dicté par le finetuning (ex réponse trop longues, style typique IA)
    b. Remise en contexte de ses actions, du prompts (Pourquoi l'utilisateur me demande de faire B ? Ne devrais-je pas utiliser A pour ça ?)
    c. Parfois, le "scolaire" n'est pas adapté pour le projet, une solution simple est parfois mieux qu'une solution propre, ou l'inverse. 
    d. Manque de conversation, l'IA fait tout pour arriver à son objectif, à part s'arrêter et poser des questions / échanger avec l'utilisateur. (Si tu demande à une IA de construire un pont, elle ne va pas te demander en quel matériaux tu le veux, même si tu as des besoins spécifiques.)
    
IV. Est-ce dangereux pour une entreprise ?
    a. Produits de moins bonne qualité (performance ou bugs) (exemples, dernier launcher de epic)
    b. Dette technique et perte de la maitrise des projets de la part des employers
    c. Prises de décisions par l'IA > Pour faire ses tâches, l'IA prend parfois des décisions qui sont cachées à l'utilisateur
    d. Diminution des capacités cognitives de utilisateurs de l'IA 

V. Est-ce que l'IA va vraiment changer la face du monde ? 
    a. Ce que l'IA produit est rarement ce qui fait la valeur d'un produit. (ex le software, ce qui fait la valeur d'un software c'est pas le code, c'est l'ux, la com qui est faite dessus, les graphismes, etc?)
    b. L'IA est 1000x plus forte que ce qu'elle était il y a quelques années et on n'a toujours pas vu de grosse disruption dans le domaine du software, qui est pourtant le domaine le plus visé par les IA. (on a vu l'adoption de l'IA, mais pas une augmentation du nombre d'app *utiles* ou de qualité/ performances de grosses app déjà existantes). Cela dit on voir une augmentation du nombre de projets perso / faits maison. L'IA est très forte pour faire des mini-apps sur mesure, mais pas pour faire un photoshop.
    c. Dans les moeurs, l'IA semble plus intéressé le "producteur" que consommateur, i.e. personne ne veut voir d'images générées par IA, à part ceux qui en créé. De plus, les créateurs IA ne citent jamais d'autres créateurs IA comme source d'inspirations, mais de vrais artistes.
