Ce sont des effets plus ou moins importants qui se succèdent dans l'histoire du peuple. Chaque fois qu'un événement se termine un autre commence, déterminé selon les caracs du peuple. Le premier événement est toujours [la génèse](la-genese) du peuple, il présente succinctement le peuple avant que ne commencent l'histoire elle-même.

## Structure

- des conditions (toutes les conditions sont binaires et liées à une caractéristique. Il peut y avoir une liste de conditions. Elles sont toutes reliées par opérateur && donc doivent toutes être vrais pour qu'il y ait déclenchement => revoir Destin pour jauger de si on peut faire mieux)
- des sous-conditions qui envoient vers d'autres événements après affichage de celui ci (les événements sont en fait des arbres d'effets conditionnels)
- du texte explicatif (parfois il n'y aura rien d'autre, il s'agit juste d'ajouter de l'ambiance). Ce texte suit la syntaxe de texte enrichi de Destin (essentiellement pour le remplacement des caracs affichées, à reprendre)
- une liste d'effets sur les caracs du peuple

## Exemples

 - **Dénombrage**
Le chef de votre peuple a demandé que toutes les tribus se décomptent pour savoir à combien de personnes se montent votre population. [population] habitants ont été dénombrés. [hommes] hommes et [femmes] femmes.
Condition : aucune

- **Conquête par violence et perfidie**
Si Sociabilité > 4 && Agressivité < -1
" Ces deux villes, Messine et Rhégion, toutes deux bâties sur le même détroit, eurent à peu près le même sort. Peu avant le temps dont nous venons de parler, les Campaniens qui étaient à la solde d'Agathoclès, charmés depuis longtemps de la beauté et des autres avantages de Messine, eurent la perfidie de s'en saisir, sous le faux-semblant d'y vivre en bonne intelligence avec les citoyens. Ils y entrèrent comme amis, mais il n'y furent pas plus tôt, qu'ils chassèrent les uns, massacrèrent les autres, prirent les femmes et les enfants de ces malheureux, selon que le hasard les fit alors tomber entre leurs mains, et partagèrent entre eux ce qu'il y avait de richesses dans la ville et dans le pays.

Peu après, leur trahison trouva des imitateurs. L'irruption de Pyrrhus en Italie et les forces qu'avaient sur mer les Carthaginois, ayant jeté la crainte et l'épouvante parmi les Rhégiens, ils implorèrent la protection et le secours des Romains. Ceux-ci vinrent au nombre de quatre mille sous la conduite de Decius Campanus. Pendant quelque temps, ils gardèrent fidèlement la ville, mais éblouis de ses agréments et des richesses des citoyens, ils firent alliance avec eux, comme avaient fait les Campaniens avec les Messinois, chassèrent une partie des habitants, égorgèrent l'autre, et se rendirent maîtres de la ville."
=> le niveau d'indépendance du peuple passe à -10 (complètement dominé et sous occupation)

 - Si la ville a **maritime >=1** : **Débarquement de pillards**
Si agressivité >= 3 & Marins>=2 les pillards sont repoussés, poursuivis sur les mers et exterminés
Si agressivité >= 3 les pillards sont repoussés
Si agressivité >=1 La ville est pillée, de nombreuses femmes enlevées en esclaves. Les hommes se sont bravement battus jusqu'à ce que les pillards se décident à fuir avec leur butin.
La ville est pillée, de nombreuses femmes enlevées en esclaves. Les hommes se sont enfuis en emportant ce qu'ils pouvaient en attendant la fin du pillage

 - Despotisme >=2, Patriarchie >= 1, Agressivité >= 1

Leur dernier roi fut Sardanapale, homme plus énervé qu'une femme. Arbaces, son lieutenant, gouverneur de la Médie, ayant obtenu, à force d'instances, la permission de paraître devant lui, jusque-là refusée à tout autre, le trouva couvert d'une robe de femme, formant un tissu de pourpre, au milieu de ses courtisanes, dont il dirigeait les travaux, et qu'il effaçait par la mollesse de ses attitudes et la lubricité de ses regards. Indigné de voir une telle femme commander à tant d'hommes de cœur, et des guerriers armés du glaive s'humilier sous une main qui manie la quenouille, il retourne vers les siens ; il leur rapporte ce qu'il a vu ; il refuse d'obéir plus longtemps à un prince qui renonce honteusement à son sexe. On conspire, on s'arme contre Sardanapale. Celui-ci, à l'approche des révoltés, loin de défendre courageusement sa couronne, cherche d'un œil timide un asile qui protège sa vie, puis, à la tête de quelques soldats en désordre, il ose enfin marcher au combat. Vaincu, assiégé dans sen palais, il fait élever un vaste bûcher, s'y jette avec ses trésors, et sait du moins mourir en homme. Arbaces, l'auteur de sa mort, lui succède au trône, et transfère l'empire des Assyriens aux Mèdes, dont il était gouverneur.