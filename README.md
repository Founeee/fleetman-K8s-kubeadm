# Projet Kubernetes — Déploiement de Fleetman

Ce dépôt contient les manifests Kubernetes et les étapes que j'ai suivies pour déployer l'application microservices **Fleetman** sur un cluster multi-nœuds monté avec **kubeadm** (1 master et 2 workers).

---

## Architecture de l'application

Les manifests sont rangés par type de ressource :
* `storage/` : le PersistentVolumeClaim (mongodb-storage) pour persister les données de MongoDB.
* `service/` : les 4 Services ClusterIP internes (fleetman-mongodb, fleetman-queue, fleetman-position-tracker, fleetman-api-gateway) et le Service NodePort (fleetman-webapp sur le port `30080`).
* `deployment/` : les 6 Deployments correspondant à ce qu'on trouve dans le fichier docker-compose.

---

## 1. Mise en place du cluster (Multipass + kubeadm)

Pour ne pas rester sur un cluster mono-nœud comme Minikube, j'ai créé 3 VMs Ubuntu 24.04 avec **Multipass** :
* `kube-master` : Control Plane (2 vCPU, 2 Go RAM, 20 Go disque)
* `kube-worker1` et `kube-worker2` : Worker Nodes (2 vCPU, 2 Go RAM, 20 Go disque chacun)

### Création des VMs

```bash
sudo snap install multipass
```
```bash
multipass launch 24.04 --name kube-master --cpus 2 --memory 2G --disk 20G
multipass launch 24.04 --name kube-worker1 --cpus 2 --memory 2G --disk 20G
multipass launch 24.04 --name kube-worker2 --cpus 2 --memory 2G --disk 20G
```
```bash
multipass list
```

### Préparation des 3 nœuds

Conformément à la [documentation officielle de kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/), on commence par désactiver le swap et activer les modules/paramètres réseau du noyau sur les 3 machines :

```bash
for node in kube-master kube-worker1 kube-worker2; do
  multipass exec $node -- sudo bash -c '
    swapoff -a
    sed -i "/ swap / s/^/#/" /etc/fstab

    cat <<EOF > /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
    modprobe overlay
    modprobe br_netfilter

    cat <<EOF > /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
    sysctl --system > /dev/null
  '
done
```

Ensuite, j'installe `containerd` ainsi que `kubelet`, `kubeadm` et `kubectl` :

```bash
for node in kube-master kube-worker1 kube-worker2; do
  multipass exec $node -- sudo bash -c '
    apt-get update -qq
    apt-get install -y -qq apt-transport-https ca-certificates curl gpg containerd

    mkdir -p /etc/containerd
    containerd config default > /etc/containerd/config.toml
    sed -i "s/SystemdCgroup = false/SystemdCgroup = true/g" /etc/containerd/config.toml
    systemctl restart containerd

    mkdir -p -m 755 /etc/apt/keyrings
    curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
    echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /" > /etc/apt/sources.list.d/kubernetes.list

    apt-get update -qq
    apt-get install -y -qq kubelet kubeadm kubectl
    apt-mark hold kubelet kubeadm kubectl
  '
done
```

### Initialisation du Control Plane et CNI (Flannel)

Sur `kube-master`, j'initialise le cluster avec le CIDR attendu par Flannel (`10.244.0.0/16`), je configure `kubectl` puis j'installe le plugin réseau **Flannel** pour permettre la communication entre Pods et démarrer `CoreDNS` :

```bash
multipass exec kube-master -- sudo kubeadm init --pod-network-cidr=10.244.0.0/16
```
```bash
multipass exec kube-master -- bash -c '
  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config
'
```
```bash
multipass exec kube-master -- kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

### Rattachement des workers

On exécute ensuite la commande `kubeadm join` affichée à la fin de l'init sur les deux workers :

```bash
multipass exec kube-worker1 -- sudo kubeadm join 10.97.0.66:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>
multipass exec kube-worker2 -- sudo kubeadm join 10.97.0.66:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>
```

### Accès depuis ma machine

Pour piloter le cluster directement depuis mon terminal Ubuntu sans passer par `multipass exec`, j'ai récupéré `/etc/kubernetes/admin.conf` et fusionné le contexte avec ma config locale :

```bash
multipass exec kube-master -- sudo cat /etc/kubernetes/admin.conf > ~/.kube/config-multipass
cp ~/.kube/config ~/.kube/config.bak
KUBECONFIG=~/.kube/config:~/.kube/config-multipass kubectl config view --flatten > ~/.kube/config-merged
mv ~/.kube/config-merged ~/.kube/config
chmod 600 ~/.kube/config
```

```bash
kubectl config use-context kubernetes-admin@kubernetes
```

```bash
kubectl get nodes -o wide
```

---

## 2. Prérequis sur le cluster avant déploiement

### Provisionneur de stockage (`local-path-provisioner`)

Contrairement à Minikube, un cluster `kubeadm` ne vient avec aucune `StorageClass` par défaut. Pour que le `PersistentVolumeClaim` de MongoDB puisse être provisionné dynamiquement, j'ai installé **Rancher `local-path-provisioner`** et défini sa `StorageClass` (`local-path`) par défaut :

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.38/deploy/local-path-storage.yaml

kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

Ce provisionneur utilise le mode `WaitForFirstConsumer`, ce qui crée le dossier sur le worker où le Pod MongoDB est planifié et ajoute automatiquement la `nodeAffinity` correspondante sur le PV.

### Création du Secret MongoDB

Pour éviter de laisser la base MongoDB accessible sans authentification et ne pas stocker d'identifiants en clair, les identifiants sont injectés via un `Secret` Kubernetes (`mongodb-secret`), partagé entre `deployment-fleetman-mongodb` et `deployment-fleetman-position-tracker`.

Il faut le créer avant de lancer les déploiements :

```bash
kubectl create secret generic mongodb-secret \
  --from-literal=username=fleetman \
  --from-literal=password='fleetman123'
```

---

## 3. Déploiement de l'application

Une fois le provisionneur et le secret en place, on applique les manifests depuis la racine du projet :

```bash
kubectl apply -f storage/ -f service/ -f deployment/
```

Vérification de l'état des ressources :

```bash
kubectl get pv,pvc
kubectl get pods -o wide
kubectl get svc,endpoints
```

L'interface web est exposée via un `NodePort` sur le port `30080`. Elle est accessible depuis le navigateur sur l'IP de n'importe quel nœud du cluster, par exemple `http://10.97.0.155:30080` ou `http://10.97.0.208:30080`.

---

## 4. Problèmes rencontré et résolution

### Pods en `CrashLoopBackOff` (`exec format error`)
Lors des premiers tests sur ma machine (`linux/amd64`), tous les pods sauf MongoDB crashaient immédiatement avec `exec format error` dans les logs (`kubectl logs <pod>`). En vérifiant les images sur Docker Hub, les tags `1.0.1` (et `1.0.0` pour la webapp) étaient compilés uniquement pour `linux/arm64`.
* **Correction :** passage de tous les microservices sur le tag `1.1.0`, qui est compilé en `linux/amd64`.

