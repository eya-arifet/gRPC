# TP6 — Configuration dynamique, gRPC unaire et streaming serveur

## Description du TP

Ce TP fait évoluer l'architecture microservices (**Spring Cloud**) en ajoutant **gRPC** entre `historique-service` et `calcul-service`. L'API REST, la passerelle et Swagger UI ne changent pas : seul le trajet interne passe en gRPC.

- **Configuration dynamique** : la limite `calcul.max-operande` est modifiée dans le dépôt Git, puis appliquée avec `POST /actuator/refresh`, sans redémarrage. Elle est remise à `2000` à la fin.
- **Comparaison des approches** :
  - configuration : `@Value` + `@RefreshScope` vs `Environment.getProperty()`
  - communication : REST direct / OpenFeign vs gRPC
- **gRPC** : appel unaire `Calculer`, puis extension en **streaming serveur** (`rpc Table`) qui renvoie la table de multiplication une ligne toutes les `500 ms`, jusqu'à `onCompleted()`.

**Ports** : chaque instance de `calcul-service` a un port REST et un port gRPC (`8081` / `9091` et `8083` / `9093`).

## Captures d'écran

### 1. Enregistrement des services sur Eureka
![Instances enregistrées sur Eureka](screenshots/eureka.png)

### 2. Validation de la limite à `500`
![Rejet hors limite avec max 500](screenshots/E2_test1.png)

### 3. Test hors limite (`a = 5000`, max `2500`)
![Rejet hors limite avec opérande 5000](screenshots/test6.png)

### 4. Appel gRPC unaire valide avec la limite à `2000` (`a = 600, b = 1`)
![Appel gRPC Calculer valide sur le port 8083](screenshots/sommevalide_finalmtest.png)

La limite est revenue à `2000` : `a = 600` est accepté et le calcul fonctionne.

### 5. Streaming serveur gRPC (`Table`)
![Streaming serveur gRPC Table dans Postman](screenshots/7operations_done.png)
- **Dépôt de configuration centralisée :** [calculatrice-config-repo](https://github.com/eya-arifet/calculatrice-config-repo)
