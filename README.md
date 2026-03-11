# Déploiement de Redis avec Docker Compose

Plusieurs configurations `docker-compose` pour déployer des instances Redis, allant d'une configuration simple à un cluster à haute disponibilité avec Redis Sentinel.

1.  [Redis Simple (`docker-compose.yaml`)](#1-redis-simple-docker-composeyaml)
2.  [Cluster Redis Master-Slave (`redis_cluster.yml`)](#2-cluster-redis-master-slave-redis_clusteryml)
3.  [Cluster Redis Haute Disponibilité (`redis_cluster-ha.yml`)](#3-cluster-redis-haute-disponibilité-avec-sentinel-redis_cluster-hayml)
    *   [Accès et Monitoring](#accès-et-monitoring)
4.  [Fichier d'Environnement (`.env`)](#4-fichier-denvironnement-env)

---

### 1. Redis Simple (`docker-compose.yaml`)
Ce fichier déploie une seule instance Redis autonome. C'est la configuration la plus simple pour démarrer avec Redis.

*   **Service** : `redis`
*   **Port** : `6379:6379`
*   **Volume** : `redis_data` pour la persistance des données.

**Utilisation** :
```bash
docker-compose -f docker-compose.yaml up
```

### 2. Cluster Redis Master-Slave (`redis_cluster.yml`)
Cette configuration met en place un cluster Redis avec une instance maître (`redis-master`) et une instance esclave (`redis-slave`). L'esclave est configuré pour répliquer les données du maître.

*   **Services** :
    *   `redis-master` : Le nœud principal pour les écritures.
    *   `redis-slave` : Une réplique du maître.
    *   `redis-commander` : Une interface web pour visualiser les données.
*   **Ports** :
    *   Master : `6379:6379`
    *   Slave : `6380:6379`
    *   Commander : `9993:8081`

**Utilisation** :
```bash
docker-compose -f redis_cluster.yml up
```

### 3. Cluster Redis Haute Disponibilité avec Sentinel (`redis_cluster-ha.yml`)
C'est la configuration la plus avancée. Elle déploie un cluster Redis avec un maître, deux esclaves, et un **Redis Sentinel** pour la surveillance et le basculement automatique (failover).

*   **Services** :
    *   `redis-master` : Le nœud maître initial.
    *   `redis-slave1`, `redis-slave2` : Deux répliques.
    *   `sentinel1` : Le nœud Sentinel qui surveille le maître. Si le maître tombe, Sentinel promeut automatiquement l'un des esclaves en nouveau maître.
    *   `redis-commander` : Connecté aux nœuds de données (master et slaves) pour la gestion visuelle.
*   **Ports** :
    *   Master : `6379:6379`
    *   Sentinel : `26379:26379`
    *   Commander : `9993:8081`

**Utilisation** :
```bash
docker-compose -f redis_cluster-ha.yml up --build
```

#### Accès et Monitoring
*   **Redis Commander (UI Données)** : Accessible via [http://localhost:9993](http://localhost:9993). C'est l'interface graphique pour voir et manipuler les données Redis.
*   **Redis Sentinel (Monitoring Cluster)** : Sentinel n'a pas d'interface web. Il s'utilise en ligne de commande via `redis-cli` sur le port 26379.
    *   **Erreur courante** : Si vous essayez d'accéder à `http://localhost:26379` dans un navigateur, vous verrez une erreur de sécurité (`Possible SECURITY ATTACK`). C'est normal, car Sentinel attend des commandes Redis, pas HTTP.
    *   **Commandes utiles** :
        ```bash
        # Se connecter au conteneur Sentinel
        docker exec -it redis-sentinel1 redis-cli -p 26379
        
        # Voir l'état du master
        sentinel master mymaster
        ```

![sentinel master mymaster](images/master-state.png)

```shell
# Voir les replicas
sentinel replicas mymaster
```

![sentinel replicas mymaster](images/master-replicate.png)

```shell
# Obtenir l'adresse IP actuelle du master
sentinel get-master-addr-by-name mymaster
```

![sentinel get-master-addr-by-name mymaster](images/master-addr-by-name.png)

### 4. Fichier d'Environnement (`.env`)

Ce fichier est utilisé pour spécifier la version de Redis à utiliser dans les configurations.

**Exemple** :
```
REDIS_VERSION=7-alpine
```

http://localhost:9993/

![Redis commander](images/redis-commander.png)

Docker

![Redis docker](images/redis-docker.png)
