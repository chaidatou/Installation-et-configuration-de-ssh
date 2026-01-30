

# README.md – Installation et configuration SSH sur Ubuntu Server

## Projet : Ubuntu Server – SSH et sécurité utilisateur

### Objectif

Ce projet a pour but de :

* Installer Ubuntu Server dans un environnement virtualisé
* Configurer SSH pour un accès sécurisé à distance
* Créer des utilisateurs dédiés
* Réduire les privilèges pour chaque utilisateur
* Comprendre les mécanismes d’authentification et de sécurité

---

### Environnement

* **Serveur** : Ubuntu Server 22.04 LTS
* **Client** : Kali Linux (VM ou autre machine)
* **Virtualisation** : VirtualBox / VMware
* **Réseau** : Bridged (IP privée pour tests)

---

### Prérequis

* ISO Ubuntu Server téléchargée
* VirtualBox ou VMware installé
* Connexion internet pour installation et mises à jour

---

## Étapes réalisées

### 1. Installation de la machine virtuelle

* Création d’une VM avec :

  * 4 Go de RAM
  * 2 CPUs
  * 90 Go de disque
  * Ubuntu Server 22.04 LTS
* Installation depuis l’ISO
* Configuration réseau en **Bridged**

---

### 2. Installation et vérification de SSH

* Vérification du service SSH :

```bash
sudo systemctl status ssh
sudo systemctl restart ssh
```

* Modification du fichier de configuration `/etc/ssh/sshd_config` :

  * `PermitRootLogin no` → désactiver le root direct
  * `AllowUsers alice bob` → limiter l’accès aux utilisateurs créés
  * `PasswordAuthentication yes` → mot de passe activé pour test
  * `PubkeyAuthentication yes` → autoriser clé publique

* Redémarrage du service après modification :

```bash
sudo systemctl restart ssh
```

---

### 3. Création des utilisateurs

* Création des comptes :

```bash
sudo adduser alice
sudo adduser bob
```

* Vérification des comptes :

```bash
getent passwd alice
getent passwd bob
```

---

### 4. Gestion des accès et des clés SSH

* Génération d’une clé SSH côté client :

```bash
ssh-keygen -t ed25519
```

* Copie de la clé publique vers le serveur :

```bash
ssh-copy-id alice@IP_DU_SERVEUR
```

* Connexion test avec la clé :

```bash
ssh alice@IP_DU_SERVEUR
```

---

### 5. Réduction des privilèges

* Interdiction du root :

```text
PermitRootLogin no
```

* Restriction des utilisateurs autorisés :

```text
AllowUsers alice bob
```

* Limitation de sudo pour chaque utilisateur :

```bash
sudo usermod -aG sudo alice   # donne sudo à alice
sudo deluser bob sudo         # retire sudo à bob
```

* Restriction des dossiers personnels :

```bash
chmod 700 /home/alice
chmod 700 /home/bob
```

* Optionnel : shell restreint pour limiter les commandes :

```bash
sudo chsh -s /bin/rbash bob
```

---

### 6. Test et validation

* Test de connexion SSH root (devrait échouer) :

```bash
ssh root@IP_DU_SERVEUR
```

* Test de connexion utilisateur avec mot de passe ou clé
* Vérification de l’utilisateur courant :

```bash
whoami
```

---

### 7. Bonnes pratiques retenues

* Utilisation d’un utilisateur non-root pour SSH
* Comptes séparés pour chaque personne
* Clés SSH individuelles
* Redémarrage du service SSH après chaque modification
* Réduction des privilèges et restriction des dossiers

---

### 8. Résultat attendu

* Serveur Ubuntu fonctionnel
* Accès SSH sécurisé
* Utilisateurs avec privilèges limités et accès restreint
  
