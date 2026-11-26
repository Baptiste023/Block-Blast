# Block Blast
Un puzzle sur grille 9 x 9. Trois pièces sont proposées, tu les poses où tu veux.
Une ligne ou une colonne pleine est effacée. La partie s'arrête quand aucune des pièces restantes ne peut être placée.

## Comment jouer : 
Clic sur une pièce en bas, maintenir, déplacer sur la grille, relâcher pour la poser.
Une prévisualisation montre où elle ira si le placement est valide. 
Espace pour rejouer après la fin.

## Spécifications :

• Fenêtre 650 x 770 px, cases de 50 px, 60 FPS

• Une trentaine de formes de pièces définies dans piece.py, couleur tirée au hasard

• Score d'une pose : nombre de cases de la pièce, multiplié par (1 + 0,2 x niveau de combo)

• Bonus d'effacement : (lignes + colonnes effacées) x 20, avec le même multiplicateur

• Le combo monte à chaque effacement et retombe à zéro si les trois pièces d'une série n'ont rien effacé

• Architecture séparée : Game, Board, Score, Renderer, détection des entrées
