Les notes seront envoyées sous la forme d'une chaine de caractères de cette forme : 

# timestamp;on/off;channel;key;velocity

* timestamp => en secondes au millième près (à confirmer)
* on/off => signaux on et off du message (0 pour off, 1 pour on)
* channel => instrument, valeur à bien comprendre
* key => int entre 0 et 127, note
* velocity => int entre 0 et 127 qui servira seulement pour la génération du son. Ne pas s'en occuper pour le mapping des touches 