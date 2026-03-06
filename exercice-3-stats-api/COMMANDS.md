# Partie 1 - Version 1.0.0

# Build de l'image
docker build -t corentinvyn/stats-api:1.0.0 .

# Lancement du conteneur
docker run -d --name stats-api-v1 -p 5001:8080 corentinvyn/stats-api:1.0.0

# Vérifier que le conteneur tourne
docker ps

# Voir les logs
docker logs stats-api-v1

# Tester l'API avec PowerShell
Invoke-RestMethod -Uri "http://localhost:5001/api/stats" `
  -Method Post `
  -ContentType "application/json" `
  -Body '{"numbers":[1,2,3,4,5]}'

# Publier l'image sur Docker Hub
docker login
docker push corentinvyn/stats-api:1.0.0

# Partie 2

# Construire l'image 2.0.0
docker build -t hello-flask:2.0.0 .

# Lancer le conteneur
docker run -d -p 5002:5000 --name hello-flask-v2 hello-flask:2.0.0

# Tester la page d'accueil
curl http://localhost:5002

# Tester /api/stats
Invoke-RestMethod -Uri "http://localhost:5001/api/stats" `
  -Method Post `
  -ContentType "application/json" `
  -Body '{"numbers":[1,2,3,4,5]}'

# Comparer la taille des images
docker images hello-flask

## Tagger latest sur 2.0.0
docker tag hello-flask:2.0.0 hello-flask:latest

# Tagger pour Docker Hub
docker tag hello-flask:1.0.0 tonusername/hello-flask:1.0.0
docker tag hello-flask:2.0.0 tonusername/hello-flask:2.0.0
docker tag hello-flask:2.0.0 tonusername/hello-flask:latest

# 9 Connexion Docker Hub
docker login

# Publier les images
docker push tonusername/hello-flask:1.0.0
docker push tonusername/hello-flask:2.0.0
docker push tonusername/hello-flask:latest

# Vérifier les tags en local
docker images | findstr hello-flask