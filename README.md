# 🛡️ AWS Honeypot Project - Cowrie Deployment

Ce projet présente le déploiement d'un Honeypot SSH de type "Medium Interaction" utilisant **Cowrie** sur une instance **AWS EC2**. L'objectif est d'intercepter les attaques par force brute et d'analyser les vecteurs d'attaque automatisés.

## 📋 Architecture Technique
- **Serveur** : Instance AWS EC2 (Ubuntu 24.04 LTS).
- **Réseau** : Redirection NAT via IPTables (Port 22 -> 2222).
- **Isolation** : Utilisateur système dédié et environnement virtuel Python.

---

##  1. Connexion et Préparation du Système

### Accès SSH (via PowerShell)
```bash
# Restriction des droits sur la clé privée
icacls.exe .\cle-honeypot.pem /inheritance:r /grant:r "${env:USERNAME}:R"

# Connexion à l'instance Cloud
ssh -i "cle-honeypot.pem" ubuntu@56.228.18.173

sudo apt update && sudo apt upgrade -y
sudo apt install git python3-virtualenv libssl-dev libffi-dev build-essential -y

**Bloc 3 : Mise en place de Cowrie**
```markdown
## 🔒 2. Installation et Isolation du Honeypot

### Création de l'utilisateur restreint
```bash
sudo adduser --disabled-password cowrie
sudo su - cowrie

git clone [http://github.com/cowrie/cowrie](http://github.com/cowrie/cowrie)
cd cowrie
python3 -m venv cowrie-env
source cowrie-env/bin/activate
pip install --upgrade pip 
pip install -r requirements.txt
pip install --editable .

**Bloc 4 : Activation et Logs**
```markdown
## ⚙️ 3. Configuration et Activation
```bash
cp etc/cowrie.cfg.dist etc/cowrie.cfg
cowrie start
sudo iptables -t nat -A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222

tail -f var/log/cowrie/cowrie.log
