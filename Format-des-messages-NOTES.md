Les notes seront envoyées sous la forme d'objets de cette forme : 

* double timestamps     => en secondes au millième près
* bool signal           => signaux on et off du message (0 pour off, 1 pour on)
* Pupitre pupitre
  * int track
  * instrument instru
    * int number        => dans [|0, 128[|
    * string name
* int key               => int entre 0 et 127, timbre
* int velocity          => int entre 0 et 127 qui servira seulement pour la génération du son. Ne pas s'en occuper pour le mapping des touches 