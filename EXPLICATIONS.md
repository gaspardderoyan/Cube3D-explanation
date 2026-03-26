# Comprendre le Raycasting 2.5D : De la géométrie à l'écran

Ce document détaille le fonctionnement d'un moteur de raycasting type Wolfenstein 3D. Le raycasting est une technique de rendu qui crée une illusion de 3D à partir d'une carte en 2D en lançant des rayons pour chaque colonne de pixels de l'écran.

## Préambule : Le temps figé de la "Game Loop"

Avant de lancer le moindre rayon, il est crucial de comprendre dans quel contexte nous opérons. Le jeu tourne dans une boucle (la *Game Loop*).
À un **instant T précis** (le calcul d'une unique *frame* ou image), **le temps est figé**.
La position du joueur (`posX`, `posY`) et les vecteurs définissant sa vision (`dirX`, `dirY` et `planeX`, `planeY`) sont des constantes absolues. *(Note : ce sont toutes des variables continues de type `float` ou `double` car le joueur se déplace librement dans le monde, pas de case en case).*

Pendant toute la durée du rendu de cette image (le balayage de l'écran de gauche à droite), ces valeurs ne changent pas. Ce n'est qu'une fois l'image entièrement dessinée et affichée que le moteur va lire les entrées clavier/souris du joueur et mettre à jour sa position ou sa rotation pour la *prochaine* itération de la boucle.

## Étape 1 : Préparer la caméra et lancer les rayons

Pour afficher notre vue, nous devons lancer un rayon pour chaque colonne de pixels de notre écran (par exemple, 320 rayons pour une résolution de 320x200).

### Pourquoi utiliser un "Camera Plane" (Vecteurs) et pas des Angles (Scalaires) ?

L'approche intuitive serait d'utiliser l'angle de vue du joueur (ex: 90°), de définir un champ de vision (FOV, ex: 60°), et de lancer des rayons de 60° à 120°. Pour chaque rayon, on utiliserait la trigonométrie : `rayDirX = cos(angle)` et `rayDirY = sin(angle)`.

**Le problème : Les performances.** Les fonctions trigonométriques (`cos`, `sin`) sont très gourmandes en ressources de calcul. Les exécuter des centaines de fois par frame, 60 fois par seconde, était impossible sur les ordinateurs des années 90.

**La solution : L'algèbre linéaire (Vecteurs).** On définit la vue avec deux vecteurs (composés de variables continues `float`) :

1. Le vecteur direction `dir` : Pointe droit devant le joueur.

2. Le vecteur `plane` (le plan de caméra) : Toujours perpendiculaire à `dir`, il représente la surface de votre écran dans le monde 2D. Sa longueur détermine le FOV (plus il est long, plus le FOV est large).

*[Insérer schéma : "Vecteurs Caméra". Description : Un point (le joueur), une flèche pointant vers l'avant ("dir"), et un segment de droite perpendiculaire au bout de "dir" représentant le "plane".]*

### La multiplication scalaire : `plane * cameraX`

Pour lancer un rayon, on balaie l'écran pixel par pixel sur l'axe X. On utilise un index `x` (une variable discrète, `int`, allant de `0` à `largeur_ecran - 1`).

On convertit ce pixel discret `x` en une coordonnée spatiale normalisée appelée `cameraX`. **`cameraX` est un nombre à virgule flottante (`float` ou `double`, donc une variable continue)**, qui va de `-1.0` (bord gauche de l'écran) à `+1.0` (bord droit), en passant par `0.0` (centre).

Pour trouver la direction exacte du rayon pour cette colonne `x`, on fait :
`RayDir = dir + (plane * cameraX)`

Que fait `plane * cameraX` ? C'est une **multiplication par un scalaire** (un nombre flottant). On prend le vecteur `plane` et on le met à l'échelle de façon continue :

* Si on est au centre de l'écran (`cameraX = 0.0`) : `plane * 0.0 = 0.0`. Le rayon part exactement dans la direction `dir`.

* Si on est tout à droite (`cameraX = 1.0`) : on ajoute l'intégralité du vecteur `plane` à `dir`.

* Si on est à mi-chemin à gauche (`cameraX = -0.5`) : on inverse le sens du vecteur `plane` (à cause du `-`) et on réduit sa longueur de moitié. On ajoute ce demi-vecteur inversé à `dir`.

On utilise ainsi une *portion* du plan pour cibler un point précis de l'écran virtuel. On vient de calculer la direction de notre rayon sans utiliser un seul sinus ou cosinus !

## Étape 2 : L'introduction du "Fisheye" (Effet œil de poisson)

C'est précisément cette méthode de fanning (l'éventail de rayons créé par `dir + plane * cameraX`) qui **introduit le problème du fisheye**.

Imaginez le joueur face à un mur parfaitement droit.

* Le rayon central (`cameraX = 0.0`) part tout droit et touche le mur à une distance *D*.

* Les rayons sur les bords (`cameraX = -1.0` ou `1.0`) partent en diagonale. Pour toucher ce même mur droit, ils doivent parcourir physiquement une distance plus longue (l'hypoténuse d'un triangle).

Si nous utilisions cette "vraie" distance (la distance euclidienne) pour dessiner nos murs, les murs sur les bords de l'écran nous paraîtraient plus éloignés. Un mur plat apparaîtrait alors bombé ou sphérique. C'est l'effet fisheye.

*[Insérer schéma : "Apparition du Fisheye". Description : Un joueur en vue de dessus face à un mur plat. 3 rayons (gauche, centre, droite). Des arcs de cercle rouges montrent que la distance réelle des rayons externes est supérieure au rayon central, créant une courbe illusoire.]*

## Étape 3 : L'algorithme DDA (Chercher l'impact)

Maintenant que nous avons la direction du rayon (`rayDirX`, `rayDirY`), nous devons avancer dans la carte (une grille 2D) pour trouver le premier mur.
Nous utilisons le **DDA (Digital Differential Analyzer)**. Plutôt que d'avancer pas à pas (ce qui serait lent et imprécis), le DDA "saute" directement d'une intersection de la grille à la suivante. 

Ici, la distinction entre continu et discret est primordiale, car on fait le pont entre un rayon géométrique (continu) et une grille de carte (discrète).

### Les variables du DDA

**Inputs (Espace continu - `float` ou `double`) :**

* `playerPosX`, `playerPosY` : Position de départ exacte.
* `rayDirX`, `rayDirY` : Vecteur de direction du rayon.

**Variables internes de progression (Espace continu - `float` ou `double`) :**

* `deltaDistX`, `deltaDistY` : La distance physique qu'un rayon doit parcourir pour traverser exactement *une* case entière de la grille en X ou en Y. Calculé via : `abs(1 / rayDirX)`.
* `sideDistX`, `sideDistY` : La distance physique que le rayon doit parcourir depuis sa position actuelle pour atteindre la *prochaine* ligne verticale (X) ou horizontale (Y) de la grille.

**Variables de grille (Espace discret - `int`) :**

* `mapX`, `mapY` : Les coordonnées strictes de la case de la grille où se trouve le rayon actuellement. (ex: la position `3.74` devient la case `3`).
* `stepX`, `stepY` : La direction du pas sur la grille (+1 ou -1). Si `rayDirX` est positif, on avance vers la droite sur l'index de la grille (`stepX = 1`), sinon vers la gauche (`stepX = -1`).

**Outputs (Ce que le DDA va nous donner - Espace discret - `int`) :**

* `mapX`, `mapY` : L'index de la case du tableau (la *map*) contenant le mur touché.
* `side` : Un booléen ou entier (0 ou 1) indiquant si on a touché un côté vertical (mur Ouest/Est) ou horizontal (mur Nord/Sud).

### La boucle algorithmique

Le code boucle tant qu'il n'a pas touché de mur (`hit == 0`) :

1. **Comparaison (`float`) :** On regarde quelle est la prochaine ligne de grille la plus proche physiquement : `sideDistX` ou `sideDistY` ?

2. **Saut (mélange `float` et `int`) :** On saute vers la plus proche.

   * *Si `sideDistX` est plus petit* : Le rayon touche une ligne verticale en premier. On ajoute `deltaDistX` à `sideDistX` (continu), on avance l'index `mapX` d'un `stepX` (discret), et on note `side = 0` (discret).

   * *Sinon* : Le rayon touche une ligne horizontale. On ajoute `deltaDistY` à `sideDistY` (continu), on avance `mapY` d'un `stepY` (discret), et on note `side = 1` (discret).

3. **Vérification (`int`) :** On regarde dans notre tableau de carte (la map) à l'index entier `[mapX][mapY]`. Y a-t-il un mur (> 0) ? Si oui, on passe `hit = 1`, la boucle s'arrête.

*[Insérer schéma : "Mécanique du DDA". Description : Une grille avec le rayon qui avance. Les segments `deltaDist` et `sideDist` sont mis en évidence en différentes couleurs pour montrer comment l'algorithme choisit de faire un pas discret en X ou en Y selon la distance physique continue la plus courte vers la prochaine ligne de la grille.]*

## Étape 4 : La correction du Fisheye

Le DDA vient de s'arrêter. Nous savons exactement *quelle* case entière a été touchée (`mapX`, `mapY`) et sur *quel* côté (`side`).
**C'est à ce moment précis que nous allons corriger le fisheye.**

Plutôt que de calculer la longueur réelle (euclidienne) du rayon depuis le joueur jusqu'au mur, nous allons calculer la **distance perpendiculaire** (Perpendicular Wall Distance). C'est la distance projetée sur le vecteur de direction de la caméra (`dir`), annulant l'éventail causé par le `plane`.

On utilise la formule analytique suivante (si on a touché un côté X, `side == 0`) :
`perpWallDist = (mapX - playerPosX + (1 - stepX) / 2) / rayDirX`
*(Une formule similaire avec Y est utilisée si `side == 1`).*

**Pourquoi ça marche ?** Cette formule repasse dans le monde continu (`float`). Elle ne calcule pas la longueur de la ligne diagonale. Elle compte le nombre exact d'intersections de grille (les `int`) franchies, projette cette valeur sur l'axe X (ou Y) continu, puis la re-projette dans la direction de la caméra en divisant par `rayDirX`.
Le résultat est une distance physique (`float`) parfaitement "droite", comme si le mur était mesuré par le rayon central de l'écran, peu importe où le rayon a tapé. Le fisheye est annulé.

*[Insérer schéma : "Correction de la Distance Perpendiculaire". Description : La même vue de dessus que pour l'introduction du fisheye, mais cette fois-ci, des lignes pointillées partent des points d'impact sur le mur et tombent perpendiculairement sur le vecteur "dir" de la caméra. Cela montre que la distance perpendiculaire est identique pour tous les points d'un mur plat face au joueur.]*

## Étape 5 : Dessiner à l'écran (Théorème de Thalès / Optique)

Nous avons maintenant notre `perpWallDist` (une valeur continue `float`) corrigée. Il ne reste plus qu'à transposer cette distance en pixels sur notre écran 2D. 
Comme un écran ne gère pas les "demi-pixels", nous devons revenir à des valeurs discrètes (`int`).

C'est le principe de la perspective classique : plus un objet est loin, plus il apparaît petit (inversement proportionnel).

1. **Calcul de la hauteur de ligne (`lineHeight`, casté en `int`) :**
   `lineHeight = (int)(hauteur_de_lecran / perpWallDist)`
   (On peut y ajouter un facteur d'échelle dépendant de la résolution pour ajuster le ratio).

2. **Calcul du point de départ et de fin (`drawStart`, `drawEnd`, castés en `int`) :**
   On veut centrer cette ligne sur l'horizon de l'écran (le milieu vertical).
   `drawStart = -lineHeight / 2 + hauteur_de_lecran / 2`
   *(Si `drawStart < 0`, on le plafonne à 0 car on ne peut pas dessiner en dehors de l'écran).*
   `drawEnd = lineHeight / 2 + hauteur_de_lecran / 2`
   *(Même chose si `drawEnd >= hauteur_de_lecran`).*

3. **Dessin :**
   Pour la colonne discrète `x` actuelle de notre écran, on trace une ligne verticale de pixels de la couleur du mur allant de l'index y `drawStart` au pixel y `drawEnd`.

La boucle principale recommence ensuite pour le pixel entier `x + 1`, et ainsi de suite jusqu'à avoir rempli l'écran entier. La frame est finie, le temps se défige, on lit les inputs du joueur, et on recommence !
