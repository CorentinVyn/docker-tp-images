# Commandes Docker - Exercice 1

# Construire l'image en version 1.0.0
docker build -t hello-flask:1.0.0 .

# Lancer le conteneur
docker run -d -p 5000:5000 --name hello-flask-container hello-flask:1.0.0

# Vérifier que l'application répond
curl http://localhost:5000

# Créer le tag latest
docker tag hello-flask:1.0.0 hello-flask:latest

# Vérifier la présence des deux tags
docker images hello-flask