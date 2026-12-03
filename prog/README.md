# Programmation

Méthodes utilisées : VScode / Firebase, 

Architecture du code : 

html : Structure de l'interface 
style (.css) :	Mise en forme
firebase (.js) :	Initialisation Firebase (Auth + Firestore)
firebase-config (.js) :	Tes clés de configuration (non versionné, créé à la main)
game (.js) :	Logique pure du jeu : constantes, thèmes, règles, calculs
state (.js) :	État local du client + références DOM + helpers d'UI
main (.js) :	Chef d'orchestre : événements, transactions Firestore
timers et ui (.js) :	Chronomètres et rendu (non fournis, mais leur rôle est clair)

<iframe width="560" height="315"
  src="https://www.youtube.com/embed/ABWCq8j8qys?si=prydXi1QfvX2tqLw"
  title="YouTube video"
  frameborder="0"
  allowfullscreen>
</iframe>

