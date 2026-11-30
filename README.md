Main.java 

*static* void afficherBilan(Parking parking) =>

Static String mention(int taux) => return"erreur"

car la fonction doit return un String, or avec les Else if, il manquait l’affichage dans le échéant.

Moto.java

toString() => immatriculation est en private dans Vehicule, il faut donc utiliser getImmatriculation()
@Override manquant

Voiture.java

Il manque super(immatriculation) dans la méthode Voiture(String immatriculation)

Ticket.java

Montant est déclaré en int, or il est déclaré en double dans Ticket => modification du type en double dans la déclaration globale

Parking.java

Il faut initialiser new Vehicule avec this.places
Probleme dans la boucle for de la fonction placesLibres() => avec l’opérateur <= on s’attend a avoir une 5eme place or il y en a que 4 déclaré. Pour éviter on met juste <.
La jauge restait bloqué dans la boucle while() car i n’était jamais inventé => i++;
Quand une place devient libre, indexDe appelle encore getImmatriculation est ça renvoie une erreur => ajouter places[i] != null && places[i].getImmatriculation() == immatriculation
Il faut aussi ajouter equals(). pour comparer deux chaines de caractères, sinon ça ne retrouve pas les véhicules initialiser.

Il faut ajouter Math.ceil() a double heure pour comptabiliser une heure après les 30lin gratuite.

