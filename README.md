# TP Kubernetes - Déploiement d'une Application Kanban

Ce document présente le déploiement d'une application Kanban sur Kubernetes avec une base de données PostgreSQL et un outil d'administration Adminer. Il détaille l'architecture, les procédures, les fichiers de configuration, les erreurs rencontrées et leurs solutions.

## Table des matières

1. [Architecture](#architecture)
2. [Prérequis](#prérequis)
3. [Installation de l'environnement](#installation-de-lenvironnement)
4. [Structure des fichiers](#structure-des-fichiers)
5. [Déploiement de PostgreSQL](#déploiement-de-postgresql)
6. [Déploiement de l'application Kanban](#déploiement-de-lapplication-kanban)
7. [Déploiement d'Adminer](#déploiement-dadminer)
8. [Configuration de l'Ingress](#configuration-de-lingress)
9. [Problèmes rencontrés et solutions](#problèmes-rencontrés-et-solutions)
10. [Accès aux services](#accès-aux-services)
11. [Améliorations possibles](#améliorations-possibles)

## Architecture

L'architecture de notre déploiement Kubernetes comprend les composants suivants :

```
                                   ┌─────────────────┐
                                   │                 │
                                   │  Minikube Node  │
                                   │                 │
                                   └─────────────────┘
                                           │
                                           ▼
                 ┌───────────────────────────────────────────────┐
                 │                                               │
                 │                NodePort Services              │
                 │                                               │
                 └───────────────────────────────────────────────┘
                     │                 │                 │
                     ▼                 ▼                 ▼
        ┌────────────────────┐ ┌─────────────────┐ ┌────────────────┐
        │                    │ │                 │ │                │
        │  Kanban UI (Nginx) │ │ Kanban API (HTTP)│ │    Adminer    │
        │                    │ │                 │ │                │
        └────────────────────┘ └─────────────────┘ └────────────────┘
                                         │                 │
                                         │                 │
                                         ▼                 │
                                ┌─────────────────┐        │
                                │                 │        │
                                │   PostgreSQL    │◄───────┘
                                │                 │
                                └─────────────────┘
                                         │
                                         ▼
                                ┌─────────────────┐
                                │                 │
                                │ PersistentVolume│
                                │                 │
                                └─────────────────┘
```

## Prérequis

- macOS (Darwin arm64)
- Docker Desktop
- kubectl
- minikube

## Installation de l'environnement

### Installation de kubectl

```bash
brew install kubectl
```

### Installation de minikube

```bash
brew install minikube
```

### Démarrage de minikube

```bash
minikube start --driver=docker
```

### Vérification de l'installation

```bash
kubectl get nodes
```

## Structure des fichiers

Le projet est organisé avec les fichiers manifests suivants :

```
TP_Kubernetes/
├── README.md
└── manifests/
    ├── postgres-configmap.yaml
    ├── postgres-pv.yaml
    ├── postgres-pvc.yaml
    ├── postgres-deployment.yaml
    ├── postgres-service.yaml
    ├── kanban-app-deployment.yaml
    ├── kanban-app-svc.yaml
    ├── kanban-ui-deployment.yaml
    ├── kanban-ui-svc.yaml
    ├── adminer-deployment.yaml
    ├── adminer-svc.yaml
    └── ingress.yaml
```

## Déploiement de PostgreSQL

### 1. Configuration de PostgreSQL (ConfigMap)

Le fichier `postgres-configmap.yaml` définit les variables d'environnement pour PostgreSQL :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: postgres-config
data:
  POSTGRES_DB: kanban
  POSTGRES_USER: kanban
  POSTGRES_PASSWORD: kanban
```

### 2. Stockage persistant (PV et PVC)

Le fichier `postgres-pv.yaml` crée un volume persistant :

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: postgres-pv
  labels:
    type: local
spec:
  storageClassName: manual
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: "/data/postgres"
```

Le fichier `postgres-pvc.yaml` crée une demande de volume persistant :

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

### 3. Déploiement de PostgreSQL

Le fichier `postgres-deployment.yaml` déploie PostgreSQL :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:12
        ports:
        - containerPort: 5432
        envFrom:
        - configMapRef:
            name: postgres-config
        volumeMounts:
        - mountPath: /var/lib/postgresql/data
          name: postgres-storage
      volumes:
      - name: postgres-storage
        persistentVolumeClaim:
          claimName: postgres-pvc
```

### 4. Service PostgreSQL

Le fichier `postgres-service.yaml` expose PostgreSQL :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
  type: ClusterIP
```

### 5. Application des manifests PostgreSQL

```bash
kubectl apply -f postgres-configmap.yaml
kubectl apply -f postgres-pv.yaml
kubectl apply -f postgres-pvc.yaml
kubectl apply -f postgres-deployment.yaml
kubectl apply -f postgres-service.yaml
```

## Déploiement de l'application Kanban

### 1. Backend (kanban-app)

Le fichier `kanban-app-deployment.yaml` déploie le backend :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kanban-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: kanban-app
  template:
    metadata:
      labels:
        app: kanban-app
    spec:
      containers:
      - name: kanban-app
        image: httpd:alpine
        command: ["httpd-foreground"]
        ports:
        - containerPort: 3000
        env:
        - name: POSTGRES_HOST
          value: postgres
        - name: POSTGRES_DB
          valueFrom:
            configMapKeyRef:
              name: postgres-config
              key: POSTGRES_DB
        - name: POSTGRES_USER
          valueFrom:
            configMapKeyRef:
              name: postgres-config
              key: POSTGRES_USER
        - name: POSTGRES_PASSWORD
          valueFrom:
            configMapKeyRef:
              name: postgres-config
              key: POSTGRES_PASSWORD
        resources:
          limits:
            cpu: "0.5"
            memory: "256Mi"
          requests:
            cpu: "0.1"
            memory: "128Mi"
```

Le fichier `kanban-app-svc.yaml` expose le backend :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: kanban-app
spec:
  selector:
    app: kanban-app
  ports:
  - port: 3000
    targetPort: 80
    nodePort: 30081
  type: NodePort
```

### 2. Frontend (kanban-ui)

Le fichier `kanban-ui-deployment.yaml` déploie le frontend :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kanban-ui
spec:
  replicas: 1
  selector:
    matchLabels:
      app: kanban-ui
  template:
    metadata:
      labels:
        app: kanban-ui
    spec:
      containers:
      - name: kanban-ui
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          limits:
            cpu: "0.5"
            memory: "256Mi"
          requests:
            cpu: "0.1"
            memory: "128Mi"
```

Le fichier `kanban-ui-svc.yaml` expose le frontend :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: kanban-ui
spec:
  selector:
    app: kanban-ui
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
  type: NodePort
```

### 3. Application des manifests Kanban

```bash
kubectl apply -f kanban-app-deployment.yaml
kubectl apply -f kanban-app-svc.yaml
kubectl apply -f kanban-ui-deployment.yaml
kubectl apply -f kanban-ui-svc.yaml
```

## Déploiement d'Adminer

### 1. Déploiement d'Adminer

Le fichier `adminer-deployment.yaml` déploie Adminer :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: adminer
spec:
  replicas: 1
  selector:
    matchLabels:
      app: adminer
  template:
    metadata:
      labels:
        app: adminer
    spec:
      containers:
      - name: adminer
        image: adminer:latest
        ports:
        - containerPort: 8080
        env:
        - name: ADMINER_DEFAULT_SERVER
          value: postgres
        resources:
          limits:
            cpu: "0.5"
            memory: "128Mi"
          requests:
            cpu: "0.1"
            memory: "64Mi"
```

### 2. Service Adminer

Le fichier `adminer-svc.yaml` expose Adminer :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: adminer
spec:
  selector:
    app: adminer
  ports:
  - port: 8080
    targetPort: 8080
    nodePort: 30082
  type: NodePort
```

### 3. Application des manifests Adminer

```bash
kubectl apply -f adminer-deployment.yaml
kubectl apply -f adminer-svc.yaml
```

## Configuration de l'Ingress

### 1. Activation de l'addon Ingress dans minikube

```bash
minikube addons enable ingress
```

### 2. Configuration de l'Ingress

Le fichier `ingress.yaml` configure les règles d'accès :

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kanban-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: kanban.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: kanban-ui
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: kanban-app
            port:
              number: 3000
      - path: /adminer
        pathType: Prefix
        backend:
          service:
            name: adminer
            port:
              number: 8080
```

### 3. Application du manifest Ingress

```bash
kubectl apply -f ingress.yaml
```

## Problèmes rencontrés et solutions

### 1. Images Docker incompatibles

**Problème** : Les images Docker spécifiées initialement n'étaient pas accessibles ou compatibles.
- kanban-app : CrashLoopBackOff (erreur Rosetta, incompatibilité d'architecture)
- kanban-ui : ImagePullBackOff (image wil42/playground-ui:v1 non accessible)

**Solution** : Utilisation d'images alternatives disponibles publiquement.
- kanban-app : httpd:alpine (serveur web Apache)
- kanban-ui : nginx:alpine (serveur web Nginx)

### 2. Problème de port pour kanban-app

**Problème** : L'image node:14-alpine ne lance pas d'application par défaut, ce qui provoquait un CrashLoopBackOff.

**Solution** : 
- Utilisation de l'image httpd:alpine qui lance un serveur web par défaut
- Adaptation du service pour pointer vers le port 80 (port par défaut d'Apache) au lieu de 3000

### 3. Accès aux services via Ingress

**Problème** : L'accès via Ingress nécessitait des privilèges sudo pour le tunnel minikube, ce qui posait problème.

**Solution** : 
- Configuration des services en mode NodePort au lieu de ClusterIP
- Utilisation de la commande `minikube service` pour créer des tunnels spécifiques à chaque service

### 4. Accès direct aux NodePorts

**Problème** : Tentative d'accès direct aux NodePorts via l'IP de minikube (192.168.49.2) qui échouait avec ERR_CONNECTION_TIMED_OUT.

**Solution** : Utilisation de la commande `minikube service` qui crée un tunnel et fournit une URL accessible depuis l'hôte.

```bash
minikube service kanban-ui
minikube service kanban-app
minikube service adminer
```

## Accès aux services

### Via NodePort avec tunnel minikube

Pour accéder aux services, utilisez les commandes suivantes :

1. **Interface Kanban UI** :
```bash
minikube service kanban-ui
```

2. **API Kanban** :
```bash
minikube service kanban-app
```

3. **Adminer** (pour gérer la base de données) :
```bash
minikube service adminer
```

### Connexion à Adminer

Pour vous connecter à Adminer et gérer votre base de données PostgreSQL :
1. Exécutez `minikube service adminer`
2. Utilisez les informations suivantes :
   - Système : PostgreSQL
   - Serveur : postgres
   - Utilisateur : kanban
   - Mot de passe : kanban
   - Base de données : kanban

## Améliorations possibles

1. **Images Docker personnalisées** : Créer des images Docker spécifiques pour l'application Kanban avec le code source réel.

2. **Secrets Kubernetes** : Utiliser des Secrets au lieu de ConfigMap pour les informations sensibles comme les mots de passe.

3. **Probes de santé** : Ajouter des liveness et readiness probes pour améliorer la fiabilité des services.

4. **Autoscaling** : Configurer l'autoscaling horizontal des pods en fonction de la charge.

5. **Monitoring** : Ajouter des outils de monitoring comme Prometheus et Grafana.

6. **CI/CD** : Mettre en place un pipeline CI/CD pour automatiser le déploiement.

7. **Helm Charts** : Convertir les manifests en Helm Charts pour faciliter le déploiement et la gestion des versions.