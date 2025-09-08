# mongodb
insérer les documents
db.contactlist.insertMany([
  { nom: "Ben", prenom: "Moris", email: "ben@gmail.com", age: 26 },
  { nom: "Kefi", prenom: "Seif", email: "kefi@gmail.com", age: 15 },
  { nom: "Emilie", prenom: "brouge", email: "emilie.b@gmail.com", age: 40 },
  { nom: "Alex", prenom: "brown", age: 4 },
  { nom: "Denzel", prenom: "Washington", age: 3 }
])


Chaque document représente un contact avec des champs nom, prenom, email (facultatif) et age.
------------------------------------------------------------------------
Afficher tous les contacts
db.contactlist.find()
-------------------------------------------
Afficher un contact par son ID
db.contactlist.findOne({ _id: ObjectId("0166555555") })


-----------------------------------------------------
Afficher les contacts avec âge > 18
db.contactlist.find({ age: { $gt: 18 } })


$gt signifie "greater than" (supérieur à).
--------------------------------------------------------
Afficher les contacts avec âge > 18 et nom contenant "ah"
db.contactlist.find({
  age: { $gt: 18 },
  nom: { $regex: "ah", $options: "i" }
})


$regex permet de chercher une chaîne partielle dans le champ nom.
$options: "i" rend la recherche insensible à la casse.
------------------------------------------------------------------------------
Mettre à jour le prénom de "Kefi Seif" en "Kefi Anis"
db.contactlist.updateOne(
  { nom: "Kefi", prenom: "Seif" },
  { $set: { prenom: "Anis" } }
)


$set permet de modifier ou ajouter un champ dans un document.
------------------------------------------------------------------------------
Supprimer les contacts avec âge < 5
db.contactlist.deleteMany({ age: { $lt: 5 } })


$lt signifie "less than" (inférieur à).
---------------------------------------------------------
Afficher la liste finale des contacts
db.contactlist.find()


<<<<<<< HEAD
Vérifie que la mise à jour et la suppression ont été effectuées correctement.
=======
Vérifie que la mise à jour et la suppression ont été effectuées correctement.
>>>>>>> 3bf1cc166a10b498975c0c81f7e850d97e53a20c
