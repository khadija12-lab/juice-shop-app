# DEV-07 – Installation et configuration du cluster Kubernetes K3s

## 1. Objectif

Installer et configurer un cluster Kubernetes K3s afin de préparer l'environnement nécessaire au déploiement de l'application OWASP Juice Shop.

## 2. Environnement de travail

| Élément | Configuration |
|---|---|
| Système d'exploitation | Ubuntu 26.04.1 LTS |
| Virtualisation | VMware Workstation |
| RAM | 6 Go |
| CPU | 4 cœurs virtuels |
| Kubernetes | K3s v1.37.2+k3s1 |
| Runtime | containerd 2.3.7-k3s1 |
| Adresse IP | 192.168.146.128 |
| Plugin réseau CNI | Flannel |

## 3. Installation de K3s

Commande utilisée :

```bash
curl -sfL https://get.k3s.io | sh -
```

Vérification du service :

```bash
sudo systemctl status k3s
```

## 4. Vérification du cluster

```bash
sudo kubectl get nodes -o wide
```

Le nœud Kubernetes est dans l'état Ready.

## 5. Vérification des composants

```bash
sudo kubectl get pods -A
sudo kubectl get deployments -A
sudo kubectl get services -A
```

Les composants principaux vérifiés sont CoreDNS, Metrics Server, Traefik et Local Path Provisioner.

## 6. Vérification des ressources

```bash
sudo kubectl top nodes
sudo kubectl top pods -A
```

Ces commandes permettent de contrôler l'utilisation du CPU et de la mémoire.

## 7. Réseau et NetworkPolicies

Le cluster utilise Flannel comme plugin réseau CNI.

Fichier de configuration identifié :

`/var/lib/rancher/k3s/agent/etc/cni/net.d/10-flannel.conflist`

La commande suivante a été exécutée :

```bash
sudo kubectl get networkpolicies -A
```

Résultat : aucune NetworkPolicy n'est actuellement configurée.

K3s intègre un contrôleur NetworkPolicy distinct de Flannel, permettant l'application des règles réseau Kubernetes.

## 8. Conclusion

L'installation de K3s et les principales vérifications du cluster ont été réalisées. Le nœud est opérationnel et les composants essentiels sont en fonctionnement.

Le cluster est préparé pour les prochaines étapes du projet, notamment le déploiement de l'application OWASP Juice Shop.
