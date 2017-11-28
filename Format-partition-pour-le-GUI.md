vector<string> list;

* Premier élement: temps en ms
* Deuxième élement: note (de 0 à n-1)
* Troisième élement: état (U pour up ou D pour down)

Par exemple, l'opération suivante correspond à la note 0 jouée entre 1s et 5s:

* list.push_back("1000");
* list.push_back("0");
* list.push_back("U");
* list.push_back("5000");
* list.push_back("0");
* list.push_back("D");
