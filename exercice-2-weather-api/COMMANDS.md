# Commandes Docker - Exercice 2

# 1 Construire l'image
docker build -t corentinvyn/weather-api:1.0.0 .

# 2 Lancer le conteneur localement
docker run -d -p 3000:3000 --name weather-api corentinvyn/weather-api:1.0.0

# 3 Tester l'endpoint santé
curl http://localhost:3000/health

# 4 Tester l'endpoint météo
curl http://localhost:3000/api/weather/paris

# 5 Se connecter à Docker Hub
docker login

# 6 Publier l'image 1.0.0
docker push corentinvyn/weather-api:1.0.0

# 7 Créer le tag latest
docker tag corentinvyn/weather-api:1.0.0 corentinvyn/weather-api:latest

# 8 Publier le tag latest
docker push corentinvyn/weather-api:latest

# 9 Vérifier les images locales
docker images | findstr weather-api