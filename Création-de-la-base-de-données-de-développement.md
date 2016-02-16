# Création de la base de données de développement

1. Se connecter dans un shell avec un utilisateur disposant des droits nécessaires à la création d'un nouvel utilisateur et d'une nouvelle base de données : `mysql -u cd -p`. 
2. Créez une base de données **projet_appli** : `CREATE DATABASE projet_appli;`.
3. Créez un utilisateur projet-appli avec le mot de passe projet-appli : `CREATE USER 'projet-appli'@'localhost' IDENTIFIED BY 'projet-appli';`.
4. Attribuez tous les droits à projet-appli sur la base de données projet_appli : `GRANT ALL PRIVILEGES ON projet_appli.* TO 'projet-appli'@'localhost';`. 
5. Mettez tout ça à jour : `FLUSH PRIVILEGES;`