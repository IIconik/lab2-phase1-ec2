# Lab 2 — EC2 et premier serveur dans le cloud

> Lancement d'une instance EC2 Ubuntu dans le VPC, connexion SSH et déploiement d'un serveur web nginx.
> Deuxième lab de la **Phase 1 — AWS Fondamentaux**.

[![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)]()
[![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04_LTS-E95420?logo=ubuntu&logoColor=white)]()
[![Status](https://img.shields.io/badge/Status-Validated-3FB950)]()

---

## 🎯 Objectif

Lancer un serveur Ubuntu dans le cloud AWS, s'y connecter en SSH et déployer nginx accessible depuis internet.

## 🏗️ Ce qui a été créé

| Ressource | Nom | Configuration |
|-----------|-----|---------------|
| **Key Pair** | keypair-lab-phase1 | RSA .pem |
| **Security Group** | web-lab-phase1 | SSH My IP + HTTP 0.0.0.0/0 |
| **Instance EC2** | ec2-web-lab-phase1 | t3.micro, Ubuntu 22.04, subnet-public-1a |

## 🔗 Chemin d'une requête HTTP

```
Navigateur → Internet → IGW → Subnet public → Security Group → EC2 → nginx
```

## 📄 Procédure

📄 **[Lab2_Phase1_EC2_Cours_Proc.pdf](./Lab2_Phase1_EC2_Cours_Proc.pdf)**

## ✅ Validation

- [x] Key pair créée et fichier .pem téléchargé
- [x] Security Group avec SSH (My IP) + HTTP (0.0.0.0/0)
- [x] Instance EC2 lancée dans subnet-public-1a
- [x] Connexion SSH réussie via MobaXterm
- [x] nginx installé et actif
- [x] http://51.44.169.130 affiche "Welcome to nginx!"

## 🔍 Erreurs rencontrées

| Erreur | Solution |
|--------|----------|
| AMI Ubuntu with SQL Server sélectionnée | Choisir Ubuntu 22.04 LTS SANS mention SQL Server |
| Mauvais Security Group attaché | Actions → Security → Change security groups |
| Navigateur redirige vers HTTPS | Taper explicitement http:// dans l'URL |

## 💰 Coûts

Instance t3.micro : ~0.0118$/heure. Stopper l'instance quand non utilisée.

## 🎓 Compétences mises en pratique

- Lancement d'instances EC2 (AMI, types, key pair)
- Security Groups (firewall AWS)
- Connexion SSH avec clé .pem
- Déploiement nginx sur Ubuntu
- Compréhension du routage AWS (IGW → subnet → SG → EC2)

---

**Parcours :** BTS SIO SISR → Bachelor ESGI Cloud/Réseaux → Mastère
**Objectif :** Cloud Infrastructure / Platform Engineer
