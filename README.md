TodoApp - React

Une application React.js de gestion de tâches avec un système d’authentification mock, CRUD complet et une interface moderne.

 Fonctionnalités

Authentification mock (inscription / connexion avec mockapi.io)

Gestion des tâches (CRUD)

Ajouter une tâche

Modifier une tâche

Supprimer une tâche

Lister toutes les tâches

Interface responsive et moderne (React + TailwindCSS + Radix UI)

Feedback utilisateur avec Toast animé et loader

Routing sécurisé (protection de certaines pages par Token)

Stack utilisée

Frontend : React.js

UI : TailwindCSS
 + Radix UI

Backend Mock : MockAPI

HTTP Client : Axios

Routing : React Router

Structure du projet
src/
│── Components/     # Composants réutilisables (Toast, Load, TaskCard, etc.)
│── Pages/          # Pages principales (Login, Signup, Dashboard, etc.)
│── App.js          # Routing global
│── index.js        # Entrée principale

Installation et Lancement

Clone le projet :

git clone https://github.com/NKJ1908/TodoApp-React.git
cd TodoApp-React


Installe les dépendances :

npm install


Lance l’application :

npm start

Déploiement

L’application peut être déployée facilement sur :

Vercel (recommandé)

Netlify

GitHub Pages

Auteur

NKJ1908

jeandzoko@gmail.com

www.linkedin.com/in/jean-n-tchougan-666778374