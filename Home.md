Welcome to the Outil-d-audit-IP-RedTeam-beta wiki!

# 🎯 RedTeam IP Audit Tool - Wiki Complet

## 📚 Table des Matières

1. [Vue d'ensemble](#vue-densemble)
2. [Installation et Configuration](#installation-et-configuration)
3. [Utilisation](#utilisation)
4. [Architecture](#architecture)
5. [Fonctionnalités Détaillées](#fonctionnalités-détaillées)
6. [Configuration Avancée](#configuration-avancée)
7. [Résolution de Problèmes](#résolution-de-problèmes)
8. [Sécurité et Bonnes Pratiques](#sécurité-et-bonnes-pratiques)
9. [Développement](#développement)
10. [FAQ](#faq)

---

## 📋 Vue d'ensemble

### Qu'est-ce que RedTeam IP Audit Tool ?

RedTeam IP Audit Tool est une suite complète d'audit de sécurité automatisée, conçue spécifiquement pour les équipes Red Team, les pentesteurs et les professionnels de la cybersécurité. L'outil combine reconnaissance passive, découverte active, tests de vulnérabilités et génération de rapports dans un workflow automatisé.

### Objectifs Principaux

- **Automatisation** : Réduire le temps d'audit manuel
- **Consistance** : Méthodologie standardisée et reproductible  
- **Documentation** : Rapports professionnels automatiques
- **Légalité** : Contrôles éthiques intégrés
- **Compatibilité** : Support universel Linux

### Architecture Générale

```
┌─────────────────────┐    ┌──────────────────────┐
│   PreCheck Script   │───▶│   Main Audit Script  │
│ • Vérifications     │    │ • Reconnaissance     │
│ • Installations     │    │ • Scanning           │
│ • Validations       │    │ • Vulnérabilités     │
└─────────────────────┘    └──────────────────────┘
                                       │
                                       ▼
                           ┌──────────────────────┐
                           │   Rapport Final      │
                           │ • PDF/Markdown       │
                           │ • Timeline           │
                           │ • Recommandations    │
                           └──────────────────────┘
```

---

## ⚙️ Installation et Configuration

### Prérequis Système

#### Systèmes d'Exploitation Supportés
- **Fedora/RHEL/CentOS** (DNF/YUM)
- **Ubuntu/Debian/Kali** (APT)
- **Arch Linux/Manjaro** (Pacman)
- **SUSE/openSUSE** (Zypper)
- **Alpine Linux** (APK)

#### Ressources Minimales
- **RAM** : 2GB min (4GB recommandés)
- **Espace disque** : 1GB libre
- **CPU** : x86_64 ou ARM64
- **Réseau** : Connexion Internet pour OSINT

### Installation Rapide

```bash
# Méthode 1: Clonage Git
git clone https://github.com/votre-org/redteam-ip-audit.git
cd redteam-ip-audit
chmod +x *.sh
./run_analyse_ip_precheck.sh

# Méthode 2: Téléchargement direct
curl -O https://raw.githubusercontent.com/votre-org/redteam-ip-audit/main/run_analyse_ip_precheck.sh
curl -O https://raw.githubusercontent.com/votre-org/redteam-ip-audit/main/analyse_ip_public_ameliore.sh
chmod +x *.sh
./run_analyse_ip_precheck.sh
```

### Configuration des APIs (Optionnel)

```bash
# Variables d'environnement
export SHODAN_API_KEY="votre_clé_shodan"
export VT_API_KEY="votre_clé_virustotal"
export CENSYS_API_ID="votre_id_censys"
export CENSYS_API_SECRET="votre_secret_censys"

# Fichier de configuration persistant
echo 'export SHODAN_API_KEY="votre_clé"' >> ~/.bashrc
source ~/.bashrc
```

#### Obtention des Clés API

| Service | URL | Gratuit | Limite |
|---------|-----|---------|--------|
| Shodan | https://account.shodan.io/ | 100 requêtes/mois | Oui |
| VirusTotal | https://www.virustotal.com/gui/join-us | 4 req/min | Oui |
| Censys | https://censys.io/register | 1000 req/mois | Oui |

---

## 🎮 Utilisation

### Lancement Standard

```bash
# Audit complet avec installation automatique
./run_analyse_ip_precheck.sh

# L'outil vous demandera :
# 1. L'adresse IP cible
# 2. Le niveau d'agressivité (1-3)
# 3. Les options spéciales (furtif, évasion)
```

### Modes d'Exécution

#### Mode Interactif (Par défaut)
```bash
./run_analyse_ip_precheck.sh
# Interface guidée avec validation des entrées
```

#### Mode Batch
```bash
# Avec variables d'environnement
export TARGET_IP="192.168.1.1"
export AGGRESSIVITY_LEVEL="2"
export STEALTH_MODE="true"
./run_analyse_ip_precheck.sh
```

### Niveaux d'Agressivité

| Niveau | Description | Outils | Temps | Discrétion |
|--------|-------------|--------|-------|------------|
| **1** | Scan léger | Ports communs, reconnaissance passive | ~15 min | Maximum |
| **2** | Scan standard | Tous ports TCP, enum services | ~45 min | Moyenne |
| **3** | Scan intensif | UDP, tests vulnérabilités, bruteforce | ~2h | Minimum |

### Options Spéciales

#### Mode Furtif
```bash
# Activation automatique de :
# • Délais entre requêtes
# • Fragmentation IP
# • Source IP spoofing (Decoy)
# • Randomisation de l'ordre des ports
```

#### Mode Évasion IDS/IPS
```bash
# Techniques d'évasion :
# • Idle scan
# • FIN/NULL/XMAS scans
# • Timing ultra-lent (T0/T1)
# • MTU discovery bypass
```

---

## 🏗️ Architecture

### Structure des Scripts

#### 1. `run_analyse_ip_precheck.sh` (Script Principal)

```bash
#!/bin/bash
# Responsabilités :
# • Vérification des prérequis
# • Installation des dépendances
# • Validation des entrées
# • Lancement de l'audit principal
# • Gestion des erreurs globales
```

**Flux d'exécution :**

```
Démarrage
    │
    ├── Détection OS/Distribution
    ├── Vérification Droits Admin
    ├── Installation Dépendances Manquantes  
    ├── Validation IP Cible
    ├── Contrôles Légaux
    └── Lancement Audit Principal
```

#### 2. `analyse_ip_public_ameliore.sh` (Moteur d'Audit)

```bash
#!/bin/bash
# Responsabilités :
# • Exécution des phases d'audit
# • Coordination des outils
# • Collecte et traitement des résultats
# • Génération des rapports
# • Timeline et logging
```

### Phases d'Audit Détaillées

#### Phase 1: Reconnaissance Passive (0-5 min)
```bash
reconnaissance_passive() {
    whois_lookup          # Informations propriétaire
    dns_enumeration       # Enregistrements DNS complets
    ssl_cert_analysis     # Certificats SSL/TLS
    geolocation_lookup    # Localisation géographique  
    reputation_check      # Réputation IP (blacklists)
}
```

#### Phase 2: OSINT et APIs (5-10 min)
```bash
osint_gathering() {
    shodan_search         # Dispositifs exposés
    virustotal_check      # Analyse sécurité
    censys_lookup         # Infrastructure publique
    bgp_analysis          # Informations routage
    historical_dns        # Historique DNS
}
```

#### Phase 3: Découverte Active (10-30 min)
```bash
active_discovery() {
    port_scan_tcp         # Nmap TCP SYN scan
    port_scan_udp         # UDP scan (si niveau ≥2)
    service_enumeration   # Détection versions (-sV)
    os_fingerprinting     # Detection OS (-O)
    script_scanning       # Scripts Nmap par défaut
}
```

#### Phase 4: Analyse Vulnérabilités (30-60 min)
```bash
vulnerability_assessment() {
    nmap_vuln_scripts     # Scripts vulnérabilités Nmap
    ssl_security_test     # Tests SSL/TLS complets
    web_security_scan     # Nikto si HTTP détecté
    smb_vulnerabilities   # Tests SMB (EternalBlue, etc.)
    ssh_security_test     # Configuration SSH
    database_enum         # Tests bases de données
}
```

#### Phase 5: Tests Spécialisés (60-90 min)
```bash
specialized_tests() {
    if [[ "$AGGRESSIVITY" -ge 2 ]]; then
        directory_bruteforce  # Gobuster/Dirb
        credential_testing    # Hydra (comptes par défaut)
        sql_injection_test    # SQLmap (si applicable)
        custom_payloads       # Tests spécifiques métier
    fi
}
```

#### Phase 6: Évasion et Furtivité (90-120 min)
```bash
evasion_tests() {
    if [[ "$EVASION_MODE" == "true" ]]; then
        ids_evasion_scan     # Scans fragmentés
        decoy_scanning       # IP sources leurres  
        timing_analysis      # Tests temporisation
        firewall_detection   # Détection WAF/Firewall
    fi
}
```

### Structure des Données

#### Arborescence des Résultats
```
redteam_audit_20241201_143022_192.168.1.1/
├── 📄 RAPPORT_EXECUTIF.md           # Synthèse management
├── 📄 RedTeam_Audit_192.168.1.1.pdf # Rapport technique complet  
├── 📄 timeline.log                  # Journal chronologique
├── 📁 recon/                        # Reconnaissance passive
│   ├── whois.txt
│   ├── dns_records.txt
│   ├── ssl_certificates.txt
│   └── geolocation.txt
├── 📁 osint/                        # Intelligence Sources Ouvertes
│   ├── shodan_results.json
│   ├── virustotal_report.json
│   ├── censys_data.json
│   └── reputation_checks.txt
├── 📁 discovery/                    # Découverte active
│   ├── nmap_tcp_scan.xml
│   ├── nmap_udp_scan.xml
│   ├── service_enumeration.txt
│   └── os_fingerprint.txt
├── 📁 vulnscan/                     # Tests vulnérabilités
│   ├── nmap_vuln_scripts.txt
│   ├── ssl_security_test.txt
│   ├── smb_vulnerabilities.txt
│   └── custom_tests/
├── 📁 web/                          # Tests applicatifs web
│   ├── nikto_scan.txt
│   ├── directory_enumeration.txt
│   ├── ssl_analysis.txt
│   └── http_headers.txt
├── 📁 enum/                         # Énumération services
│   ├── smb_enumeration.txt
│   ├── ssh_enumeration.txt
│   ├── dns_zone_transfer.txt
│   └── snmp_enumeration.txt
├── 📁 bruteforce/                   # Tests brute force
│   ├── hydra_results.txt
│   ├── credential_tests.txt
│   └── default_passwords.txt
├── 📁 evasion/                      # Tests d'évasion
│   ├── fragmentation_tests.txt
│   ├── decoy_scan_results.txt
│   ├── timing_analysis.txt
│   └── firewall_detection.txt
└── 📁 logs/                         # Journaux détaillés
    ├── debug.log
    ├── error.log
    └── performance.log
```

---

## 🔧 Fonctionnalités Détaillées

### Reconnaissance Passive

#### Analyse WHOIS
```bash
whoisResult=$(whois "$target" 2>/dev/null)
echo "🔍 === INFORMATIONS WHOIS ===" 
echo "$whoisResult" | grep -E "(registr|admin|tech|abuse|netname|country|orgname)" 

# Extraction automatique :
# • Nom organisation
# • Pays d'enregistrement  
# • Contacts administratifs
# • Plajes IP assignées
# • Date d'enregistrement/expiration
```

#### Énumération DNS Complète  
```bash
dns_enumeration() {
    local target=$1
    
    # Enregistrements standards
    for record_type in A AAAA MX NS TXT CNAME SOA; do
        dig +short $record_type $target
    done
    
    # Tests zone transfer
    for ns_server in $(dig +short NS $target); do
        dig @$ns_server AXFR $target
    done
    
    # Reverse DNS
    dig +short -x $target
    
    # Sous-domaines communs
    for subdomain in www mail ftp admin api dev test staging; do
        dig +short $subdomain.$target
    done
}
```

#### Analyse Géolocalisation
```bash
geolocation_analysis() {
    # Avec geoiplookup (si disponible)
    if command -v geoiplookup &> /dev/null; then
        geoiplookup $target
    fi
    
    # Avec API ipapi.co
    curl -s "https://ipapi.co/$target/json/" | jq '.'
    
    # Extraction données utiles :
    # • Pays, région, ville
    # • FAI et organisation  
    # • Coordonnées GPS
    # • Fuseau horaire
    # • Type de connexion
}
```

### APIs OSINT

#### Intégration Shodan
```bash
shodan_search() {
    if [[ -n "$SHODAN_API_KEY" ]]; then
        local api_url="https://api.shodan.io/shodan/host/$target?key=$SHODAN_API_KEY"
        local result=$(curl -s "$api_url")
        
        # Parsing des résultats
        echo "$result" | jq -r '.data[] | "\(.port)/\(.transport) - \(.product) \(.version)"'
        
        # Extraction vulnérabilités connues
        echo "$result" | jq -r '.vulns[]?' 2>/dev/null
        
        # Tags de sécurité
        echo "$result" | jq -r '.tags[]?' 2>/dev/null
    fi
}
```

#### Intégration VirusTotal
```bash
virustotal_check() {
    if [[ -n "$VT_API_KEY" ]]; then
        local api_url="https://www.virustotal.com/vtapi/v2/ip-address/report"
        local result=$(curl -s -X POST "$api_url" \
            --data "apikey=$VT_API_KEY" \
            --data "ip=$target")
            
        # Analyse réputation
        local positives=$(echo "$result" | jq -r '.positives // 0')
        local total=$(echo "$result" | jq -r '.total // 0')
        
        echo "🛡️ Réputation VirusTotal: $positives/$total moteurs détectent des activités suspectes"
        
        # URLs associées récentes
        echo "$result" | jq -r '.detected_urls[]? | "\(.url) - \(.total)/\(.positives)"'
    fi
}
```

### Découverte Active

#### Scanning de Ports Optimisé
```bash
optimize_port_scan() {
    local target=$1
    local aggressivity=$2
    
    case $aggressivity in
        1) # Scan léger - Ports communs
           nmap -sS -T4 --top-ports 1000 -oX nmap_light.xml $target
           ;;
        2) # Scan standard - Tous ports TCP
           nmap -sS -T4 -p- -oX nmap_standard.xml $target
           ;;  
        3) # Scan intensif - TCP + UDP
           nmap -sS -sU -T4 -p- -oX nmap_intensive.xml $target
           # Scan UDP des ports communs (plus rapide)
           nmap -sU --top-ports 200 -oX nmap_udp.xml $target
           ;;
    esac
}
```

#### Énumération de Services
```bash
service_enumeration() {
    local target=$1
    
    # Détection versions et scripts par défaut
    nmap -sV -sC -O -oX service_enum.xml $target
    
    # Scripts spécifiques par service
    nmap --script ssh-enum-algos,ssh-hostkey $target -p 22
    nmap --script http-enum,http-title,http-headers $target -p 80,443
    nmap --script smb-protocols,smb-security-mode $target -p 445
    nmap --script dns-zone-transfer $target -p 53
    
    # Énumération SNMP si détecté
    if nmap -sU -p 161 $target | grep -q "open"; then
        snmpwalk -v1 -c public $target
        snmpwalk -v2c -c public $target  
    fi
}
```

### Tests de Vulnérabilités

#### Scripts Nmap Vulnérabilités
```bash
vulnerability_scripts() {
    local target=$1
    
    # Scripts vulnérabilités génériques
    nmap --script vuln -oX vuln_scan.xml $target
    
    # Tests spécifiques critiques
    nmap --script smb-vuln-ms17-010 $target -p 445  # EternalBlue
    nmap --script ssl-heartbleed $target -p 443     # Heartbleed  
    nmap --script rdp-vuln-ms12-020 $target -p 3389 # BlueKeep
    nmap --script http-shellshock $target -p 80,443 # Shellshock
    
    # Tests injection
    nmap --script http-sql-injection $target -p 80,443
    nmap --script http-stored-xss $target -p 80,443
}
```

#### Analyse SSL/TLS Complète
```bash
ssl_comprehensive_test() {
    local target=$1
    local port=${2:-443}
    
    # SSLScan pour analyse complète
    if command -v sslscan &> /dev/null; then
        sslscan --xml=ssl_analysis.xml $target:$port
    fi
    
    # Tests scripts Nmap SSL
    nmap --script ssl-enum-ciphers $target -p $port
    nmap --script ssl-cert $target -p $port  
    nmap --script ssl-date $target -p $port
    nmap --script ssl-heartbleed $target -p $port
    nmap --script ssl-poodle $target -p $port
    nmap --script ssl-ccs-injection $target -p $port
    
    # Test configuration moderne
    curl -I --tlsv1.2 https://$target 2>/dev/null
    curl -I --tlsv1.3 https://$target 2>/dev/null
}
```

### Tests Web Spécialisés

#### Scanner Nikto
```bash
web_security_scan() {
    local target=$1
    
    # Détection services web
    local web_ports=$(nmap -sS --top-ports 1000 $target | grep -E "(80|443|8080|8443)" | grep "open" | cut -d'/' -f1)
    
    for port in $web_ports; do
        echo "🌐 Scan web sur port $port"
        
        # Nikto scan complet
        nikto -h $target -p $port -output nikto_$port.txt
        
        # Tests spécifiques
        curl -I http://$target:$port/ > http_headers_$port.txt
        whatweb http://$target:$port/ > whatweb_$port.txt
        
        # Directory enumeration
        if command -v gobuster &> /dev/null; then
            gobuster dir -u http://$target:$port -w /usr/share/wordlists/common.txt -o gobuster_$port.txt
        elif command -v dirb &> /dev/null; then
            dirb http://$target:$port /usr/share/wordlists/common.txt -o dirb_$port.txt
        fi
    done
}
```

### Mode Furtif et Évasion

#### Techniques de Furtivité
```bash
stealth_scanning() {
    local target=$1
    
    echo "🥷 Activation mode furtif..."
    
    # Scan avec délais importants
    nmap -sS -T1 -f --source-port 53 --data-length 25 $target
    
    # Utilisation de leurres (decoy)
    nmap -sS -D RND:10 $target
    
    # Scan idle/zombie (nécessite host zombie)
    # nmap -sI zombie_host $target
    
    # Fragmentation IP
    nmap -f -sS $target
    
    # Randomisation ordre des ports
    nmap --randomize-hosts $target
}
```

#### Tests d'Évasion IDS/IPS
```bash
ids_evasion_tests() {
    local target=$1
    
    echo "🔍 Tests d'évasion IDS/IPS..."
    
    # Scans FIN/NULL/XMAS
    nmap -sF $target  # FIN scan
    nmap -sN $target  # NULL scan  
    nmap -sX $target  # XMAS scan
    
    # Fragments overlapping
    nmap --mtu 8 $target
    
    # Bad checksums (certains IDS ignorent)
    nmap --badsum $target
    
    # Timing ultra-lent  
    nmap -T0 $target
    
    # Tests protocoles alternatifs
    hping3 -c 5 -S -p 80 $target
}
```

---

## ⚙️ Configuration Avancée

### Variables d'Environnement

#### Configuration Générale
```bash
# Fichier ~/.bashrc ou ~/.profile
export REDTEAM_CONFIG_DIR="$HOME/.redteam"
export REDTEAM_REPORTS_DIR="$HOME/redteam_reports"
export REDTEAM_WORDLISTS="/usr/share/wordlists"
export REDTEAM_DEBUG="false"
export REDTEAM_THREADS="10"
export REDTEAM_TIMEOUT="30"
```

#### Configuration APIs
```bash
# APIs configuration
export SHODAN_API_KEY="votre_clé_shodan"
export VT_API_KEY="votre_clé_virustotal"  
export CENSYS_API_ID="votre_id_censys"
export CENSYS_API_SECRET="votre_secret_censys"
export BGPVIEW_API_KEY="optionnel"

# Rate limiting
export API_RATE_LIMIT="true"
export API_DELAY="1"  # secondes entre requêtes
```

#### Configuration Réseau
```bash
# Interface réseau spécifique
export INTERFACE="eth0"  

# Proxy/VPN
export HTTP_PROXY="http://proxy:8080"
export HTTPS_PROXY="https://proxy:8080"
export SOCKS_PROXY="socks5://127.0.0.1:9050"  # Tor

# DNS personnalisés
export DNS_SERVERS="8.8.8.8,1.1.1.1"
```

### Fichiers de Configuration

#### `/etc/redteam/config.conf`
```ini
[general]
default_aggressivity=2
default_threads=10  
timeout=30
debug_mode=false

[apis]
shodan_enabled=true
virustotal_enabled=true  
censys_enabled=false
rate_limit=true

[scanning]  
tcp_scan_technique=syn
udp_scan_enabled=true
service_detection=true
os_fingerprinting=true
script_scanning=true

[evasion]
fragmentation=true
decoy_count=5
timing_template=4
source_port_randomization=true

[reporting]
format=pdf,markdown
include_raw_data=true
executive_summary=true
timeline_enabled=true
```

### Wordlists et Dictionnaires

#### Structure Recommandée
```
/usr/share/wordlists/redteam/
├── directories/
│   ├── common.txt              # Répertoires web courants
│   ├── admin_panels.txt        # Panneaux d'administration
│   └── api_endpoints.txt       # Endpoints API
├── passwords/
│   ├── default_credentials.txt # Identifiants par défaut
│   ├── common_passwords.txt    # Mots de passe courants
│   └── industry_specific.txt   # Spécifique métier
├── usernames/
│   ├── common_users.txt        # Utilisateurs courants
│   ├── admin_users.txt         # Comptes administrateurs
│   └── service_accounts.txt    # Comptes de service
└── subdomains/
    ├── common_subdomains.txt   # Sous-domaines courants
    └── cloud_subdomains.txt    # Spécifique cloud
```

### Personnalisation des Scripts

#### Hooks Personnalisés
```bash
# ~/.redteam/hooks/pre_scan.sh
#!/bin/bash
echo "🎯 Démarrage audit personnalisé pour $TARGET_IP"
# Vos vérifications personnalisées ici

# ~/.redteam/hooks/post_scan.sh  
#!/bin/bash
echo "📊 Finalisation audit pour $TARGET_IP"
# Post-traitement personnalisé (Slack, Email, etc.)
```

#### Modules Personnalisés
```bash
# ~/.redteam/modules/custom_vuln_test.sh
#!/bin/bash
custom_vulnerability_test() {
    local target=$1
    echo "🔍 Test de vulnérabilité personnalisé sur $target"
    
    # Votre logique de test ici
    # Exemple: Test spécifique à votre environnement
    
    return 0
}
```

---

## 🚨 Résolution de Problèmes

### Problèmes Courants

#### 1. Échec Installation Dépendances

**Symptôme** : Erreur lors de l'installation automatique
```
Error: Package 'nmap' not found
```

**Solutions** :
```bash
# Mettre à jour les dépôts
sudo apt update && sudo apt upgrade  # Debian/Ubuntu
sudo dnf clean all && sudo dnf update  # Fedora

# Installation manuelle
sudo apt install nmap masscan nikto hydra  # Debian/Ubuntu
sudo dnf install nmap masscan nikto hydra  # Fedora

# Vérifier les dépôts activés
sudo apt policy nmap  # Debian/Ubuntu
dnf repolist  # Fedora
```

#### 2. Permissions insuffisantes  

**Symptôme** : Raw sockets nécessaires
```
nmap: You requested a scan type which requires raw sockets
```

**Solutions** :
```bash
# Option 1: Utiliser sudo pour les scans
sudo ./run_analyse_ip_precheck.sh

# Option 2: Capabilities Linux
sudo setcap cap_net_raw+ep $(which nmap)

# Option 3: Scan uniquement TCP Connect  
# Modifier dans le script: nmap -sT au lieu de -sS
```

#### 3. APIs Non Fonctionnelles

**Symptôme** : Erreurs API ou quotas dépassés
```bash
# Diagnostic APIs
curl -s "https://api.shodan.io/account/profile?key=$SHODAN_API_KEY"

# Test VirusTotal
curl -X POST "https://www.virustotal.com/vtapi/v2/ip-address/report" \
     --data "apikey=$VT_API_KEY&ip=8.8.8.8"

# Vérifier quotas
echo "Shodan credits: $(curl -s "https://api.shodan.io/account/profile?key=$SHODAN_API_KEY" | jq .credits)"
```

#### 4. Problèmes de Réseau

**Symptôme** : Timeouts ou connexions refusées
```bash
# Test connectivité base
ping -c 4 $TARGET_IP
traceroute $TARGET_IP

# Test résolution DNS
nslookup $TARGET_IP
dig $TARGET_IP

# Test routes
ip route get $TARGET_IP

# Vérifier firewall local
sudo iptables -L
sudo ufw status  # Ubuntu
firewall-cmd --list-all  # Fedora
```

### Mode Debug

#### Activation Debug Complet
```bash
# Variables debug
export DEBUG=true
export VERBOSE=true
export TRACE=true

# Lancement avec logging détaillé
bash -x ./run_analyse_ip_precheck.sh 2>&1 | tee debug.log
```

#### Logs Détaillés
```bash
# Timeline avec horodatage précis
tail -f redteam_audit_*/timeline.log

# Logs par composant
tail -f redteam_audit_*/logs/nmap.log
tail -f redteam_audit_*/logs/api.log  
tail -f redteam_audit_*/logs/error.log
```

### Tests de Validation

#### Script de Test Intégré
```bash
#!/bin/bash
# test_redteam_tool.sh

# Test 1: Vérification dépendances
check_dependencies() {
    for tool in nmap curl dig whois traceroute; do
        if ! command -v $tool &> /dev/null; then
            echo "❌ $tool non installé"
            return 1
        else
            echo "✅ $tool disponible"
        fi
    done
}

# Test 2: Test APIs
test_apis() {
    if [[ -n "$SHODAN_API_KEY" ]]; then
        local test=$(curl -s "https://api.shodan.io/api-info?key=$SHODAN_API_KEY")
        if echo "$test" | grep -q "plan"; then
            echo "✅ API Shodan fonctionnelle"
        else
            echo "❌ API Shodan problématique"  
        fi
    fi
}

# Test 3: Permissions
test_permissions() {
    if [[ $(id -u) -eq 0 ]]; then
        echo "⚠️  Exécution en root (non recommandé sauf pour raw sockets)"
    fi
    
    # Test création fichiers
    if touch /tmp/redteam_test 2>/dev/null; then
        echo "✅ Permissions écriture OK"
        rm /tmp/redteam_test
    else
        echo "❌ Problème permissions écriture"
    fi
}

# Exécution tests
check_dependencies
test_apis
test_permissions
```

---

## 🔒 Sécurité et Bonnes Pratiques

### Aspects Légaux

#### Checklist Pré-Audit
- [ ] **Autorisation écrite** obtenue du propriétaire
- [ ] **Scope défini** clairement (IPs, domaines, exclusions)  
- [ ] **Fenêtre temporelle** définie et respectée
- [ ] **Contact d'urgence** disponible 24/7
- [ ] **Assurance cyber** valide et suffisante
- [ ] **Conformité réglementaire** vérifiée (GDPR, etc.)
- [ ] **Tests hors production** privilégiés

#### Documentation Obligatoire
```bash
# Avant chaque audit
echo "=== AUDIT AUTHORIZATION ===" > audit_authorization.txt
echo "Date: $(date)" >> audit_authorization.txt  
echo "Target: $TARGET_IP" >> audit_authorization.txt
echo "Authorized by: [NOM_RESPONSABLE]" >> audit_authorization.txt
echo "Scope: [DESCRIPTION_DETAILLEE]" >> audit_authorization.txt
echo "Duration: [DATE_DEBUT] to [DATE_FIN]" >> audit_authorization.txt
echo "Contact: [EMAIL_TELEPHONE]" >> audit_authorization.txt
```

### Sécurité Opérationnelle

#### Isolation Réseau
```bash
# Utilisation VPN obligatoire pour tests externes
openvpn --config client.ovpn

# Proxy/Tor pour anonymisation (si autorisé)
export http_proxy="socks5://127.0.0.1:9050"
export https_proxy="socks5://127.0.0.1:9050"

# VLAN dédié pour tests internes
ip link add link eth0 name eth0.100 type vlan id 100
ip addr add 192.168.100.10/24 dev eth0.100
```

#### Chiffrement des Données
```bash
# Chiffrement rapports sensibles
gpg --symmetric --cipher-algo AES256 rapport_audit.pdf

# Stockage sécurisé  
mkdir -p ~/.redteam/encrypted
encfs ~/.redteam/encrypted ~/.redteam/reports

# Effacement sécurisé
shred -vfz -n 3 fichier_sensible.txt
```

#### Gestion des Logs
```bash
# Rotation automatique des logs
logrotate_config() {
    cat > /etc/logrotate.d/redteam << 'EOF'
/var/log/redteam/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    create 640 redteam redteam
}
EOF
}

# Centralisation logs (si SIEM disponible)
rsyslog_forward() {
    echo "*.* @@siem.company.com:514" >> /etc/rsyslog.conf
    systemctl restart rsyslog
}
```

### Détection et Contre-Mesures

#### Détection Scans
```bash
# Monitoring réseau côté défenseur
tcpdump -i eth0 -w scan_detection.pcap "host $ATTACKER_IP"

# Signatures Suricata/Snort pour détection
alert tcp any any -> any any (msg:"Nmap OS Detection"; \
    flags:!A; window:1024; sid:1000001;)
    
alert tcp any any -> any any (msg:"Nmap SYN Scan"; \
    flags:S; ack:0; sid:1000002;)
```

#### Contre-Mesures Adaptatives
```bash
# Adaptation dynamique selon détection
if grep -q "scan detected" /var/log/security.log; then
    echo "🔍 Détection possible - Passage mode ultra-furtif"
    export STEALTH_MODE="maximum"
    export TIMING_TEMPLATE="0"  # T0 = paranoid
    sleep $((RANDOM % 300))     # Pause aléatoire
fi
```

### Bonnes Pratiques Techniques

#### Performance et Fiabilité
```bash
# Limitation ressources système
ulimit -n 65535    # Augmenter file descriptors
ulimit -u 32768    # Augmenter processus max

# Parallélisation intelligente
export THREADS_MAX=$(nproc --all)
export THREADS_SAFE=$((THREADS_MAX / 2))

# Gestion mémoire
monitor_memory() {
    while true; do
        local mem_usage=$(free | grep Mem | awk '{print ($3/$2) * 100.0}')
        if (( $(echo "$mem_usage > 80" | bc -l) )); then
            echo "⚠️ Mémoire haute: ${mem_usage}% - Pause scan"
            sleep 30
        fi
        sleep 10
    done &
}
```

#### Backup et Récupération
```bash
# Sauvegarde incrémentale résultats
backup_results() {
    local backup_dir="/backup/redteam/$(date +%Y%m%d)"
    mkdir -p "$backup_dir"
    
    # Sauvegarde avec compression
    tar -czf "$backup_dir/audit_$(date +%H%M%S).tar.gz" \
        redteam_audit_* --exclude='*.log'
    
    # Synchronisation cloud (si autorisé)
    # rsync -avz "$backup_dir/" user@backup-server:/redteam/
}

# Point de reprise après interruption
recovery_checkpoint() {
    echo "$(date): Phase $CURRENT_PHASE completed" >> .checkpoint
    
    # Sauvegarde état
    declare -p | grep "^declare -x" > .env_backup
}
```

---

## 💻 Développement

### Architecture du Code

#### Structure Modulaire
```
src/
├── core/                    # Fonctions principales
│   ├── initialization.sh   # Initialisation et validations
│   ├── dependency_check.sh # Gestion dépendances
│   ├── network_utils.sh    # Utilitaires réseau
│   └── logging.sh          # Système de logging
├── modules/                # Modules fonctionnels
│   ├── reconnaissance.sh   # Reconnaissance passive
│   ├── osint.sh           # OSINT et APIs
│   ├── scanning.sh        # Découverte active
│   ├── vulnerabilities.sh # Tests vulnérabilités
│   ├── web_security.sh    # Tests web
│   └── evasion.sh         # Techniques furtivité
├── reporting/             # Génération rapports
│   ├── markdown_generator.sh
│   ├── pdf_generator.sh
│   └── timeline_analyzer.sh
└── config/               # Fichiers configuration
    ├── default.conf
    ├── apis.conf
    └── wordlists.conf
```

#### Standards de Code

##### Conventions de Nommage
```bash
# Variables globales (UPPERCASE)
readonly TARGET_IP="$1"
readonly AGGRESSIVITY_LEVEL="$2"
readonly OUTPUT_DIR="redteam_audit_$(date +%Y%m%d_%H%M%S)_${TARGET_IP}"

# Variables locales (lowercase)
local scan_result=""
local port_list=""
local service_info=""

# Fonctions (snake_case)
perform_reconnaissance() { }
generate_final_report() { }
validate_target_ip() { }

# Constantes (SCREAMING_SNAKE_CASE)
readonly NMAP_DEFAULT_OPTS="-sS -T4 -Pn"
readonly API_RATE_LIMIT_DELAY=2
readonly MAX_CONCURRENT_SCANS=10
```

##### Gestion d'Erreurs
```bash
# Fonction de gestion d'erreurs standardisée
handle_error() {
    local exit_code=$?
    local line_number=$1
    local function_name="${FUNCNAME[1]}"
    
    log_error "Erreur ligne $line_number dans $function_name (code: $exit_code)"
    
    # Nettoyage ressources
    cleanup_resources
    
    # Rapport d'erreur
    echo "ERREUR: $exit_code" >> "$OUTPUT_DIR/error_report.txt"
    
    exit $exit_code
}

# Activation trap pour toutes les erreurs
trap 'handle_error $LINENO' ERR
set -euo pipefail  # Strict mode
```

##### Logging Structuré
```bash
# Système de logging multi-niveaux
log_debug() {
    [[ "$DEBUG" == "true" ]] && echo "[DEBUG] $(date '+%H:%M:%S') $*" >&2
}

log_info() {
    echo "[INFO] $(date '+%H:%M:%S') $*" | tee -a "$LOG_FILE"
}

log_warning() {
    echo "[WARN] $(date '+%H:%M:%S') $*" | tee -a "$LOG_FILE" >&2
    echo "$(date): WARNING - $*" >> "$OUTPUT_DIR/warnings.log"
}

log_error() {
    echo "[ERROR] $(date '+%H:%M:%S') $*" | tee -a "$LOG_FILE" >&2
    echo "$(date): ERROR - $*" >> "$OUTPUT_DIR/errors.log"
}

# Timeline détaillée
log_timeline() {
    local phase="$1"
    local action="$2"
    echo "$(date '+%Y-%m-%d %H:%M:%S')|$phase|$action" >> "$OUTPUT_DIR/timeline.log"
}
```

### APIs et Intégrations

#### Framework API Générique
```bash
# Classe base pour APIs
api_call() {
    local service="$1"
    local endpoint="$2"
    local method="${3:-GET}"
    local data="$4"
    local api_key="$5"
    
    # Rate limiting
    if [[ "$API_RATE_LIMIT" == "true" ]]; then
        sleep "$API_DELAY"
    fi
    
    # Construction requête
    local url="${API_ENDPOINTS[$service]}$endpoint"
    local headers=("-H" "User-Agent: RedTeam-Audit-Tool/1.0")
    
    if [[ -n "$api_key" ]]; then
        headers+=("-H" "Authorization: Bearer $api_key")
    fi
    
    # Exécution avec retry
    local max_retries=3
    local retry_count=0
    
    while [[ $retry_count -lt $max_retries ]]; do
        local response=$(curl -s "${headers[@]}" -X "$method" \
                        ${data:+--data "$data"} "$url")
        
        if [[ $? -eq 0 ]] && [[ -n "$response" ]]; then
            echo "$response"
            return 0
        fi
        
        ((retry_count++))
        sleep $((retry_count * 2))  # Backoff exponentiel
    done
    
    log_error "API call failed after $max_retries attempts: $url"
    return 1
}
```

#### Parser JSON Robuste
```bash
# Parser JSON sans dépendance jq
parse_json() {
    local json="$1"
    local key="$2"
    
    # Méthode 1: avec jq (si disponible)
    if command -v jq &> /dev/null; then
        echo "$json" | jq -r ".$key // empty"
        return
    fi
    
    # Méthode 2: parser Bash natif (basique)
    local pattern="\"$key\"[[:space:]]*:[[:space:]]*\"([^\"]*)\""
    if [[ $json =~ $pattern ]]; then
        echo "${BASH_REMATCH[1]}"
    fi
}
```

### Tests et Validation

#### Suite de Tests Automatisés
```bash
#!/bin/bash
# tests/run_tests.sh

# Test unitaires fonctions core
test_ip_validation() {
    local test_cases=(
        "192.168.1.1:valid"
        "10.0.0.1:valid"  
        "256.1.1.1:invalid"
        "not_an_ip:invalid"
        "::1:valid"  # IPv6
    )
    
    for test_case in "${test_cases[@]}"; do
        local ip="${test_case%:*}"
        local expected="${test_case#*:}"
        
        if validate_ip_address "$ip"; then
            local result="valid"
        else
            local result="invalid"
        fi
        
        if [[ "$result" == "$expected" ]]; then
            echo "✅ Test IP $ip: $result (attendu: $expected)"
        else
            echo "❌ Test IP $ip: $result (attendu: $expected)"
            return 1
        fi
    done
}

# Tests d'intégration  
test_nmap_integration() {
    local test_ip="scanme.nmap.org"
    
    # Test scan basique
    if nmap -sT -p 80 "$test_ip" &>/dev/null; then
        echo "✅ Intégration Nmap fonctionnelle"
    else
        echo "❌ Problème intégration Nmap"
        return 1
    fi
}

# Tests APIs
test_api_connectivity() {
    if [[ -n "$SHODAN_API_KEY" ]]; then
        local response=$(curl -s "https://api.shodan.io/api-info?key=$SHODAN_API_KEY")
        if echo "$response" | grep -q "plan"; then
            echo "✅ API Shodan accessible"
        else
            echo "❌ API Shodan inaccessible"
        fi
    fi
}

# Tests de charge
stress_test() {
    local concurrent_scans=5
    local test_targets=("8.8.8.8" "1.1.1.1" "208.67.222.222")
    
    echo "🔬 Test de charge: $concurrent_scans scans simultanés"
    
    for target in "${test_targets[@]:0:$concurrent_scans}"; do
        (
            export DEBUG=false
            timeout 60 ./analyse_ip_public_ameliore.sh "$target" 1 false false 2>/dev/null
        ) &
    done
    
    wait
    echo "✅ Tests de charge terminés"
}
```

### Contribution au Projet

#### Workflow de Développement
```bash
# 1. Fork du repository
git clone https://github.com/votre-username/redteam-ip-audit.git
cd redteam-ip-audit

# 2. Création branche feature
git checkout -b feature/nouvelle-fonctionnalite

# 3. Développement avec tests
./tests/run_tests.sh

# 4. Commit avec convention
git commit -m "feat: ajout scanner vulnérabilités XYZ

- Implémentation détection CVE-2023-XXXX  
- Ajout tests unitaires
- Documentation mise à jour"

# 5. Push et Pull Request
git push origin feature/nouvelle-fonctionnalite
```

#### Standards Pull Request
```markdown
## Description
Brève description de la fonctionnalité/correction

## Type de changement
- [ ] Bug fix (correction non-breaking)
- [ ] Nouvelle fonctionnalité (ajout non-breaking)
- [ ] Breaking change (correction/fonctionnalité qui casse la compatibilité)
- [ ] Documentation uniquement

## Tests effectués  
- [ ] Tests unitaires passent
- [ ] Tests d'intégration OK
- [ ] Tests manuels sur distributions cibles

## Checklist
- [ ] Code suit les standards du projet
- [ ] Auto-review effectuée
- [ ] Documentation mise à jour
- [ ] Tests ajoutés/mis à jour
```

---

## ❓ FAQ (Foire Aux Questions)

### Questions Générales

**Q: L'outil est-il légal à utiliser ?**
R: L'outil lui-même est légal. Son utilisation doit respecter la législation locale et nécessite une autorisation écrite du propriétaire des systèmes testés.

**Q: Puis-je utiliser l'outil sur des systèmes cloud publics ?**  
R: Non, sauf autorisation explicite du fournisseur cloud. AWS, Azure, GCP ont des politiques spécifiques pour les tests de pénétration.

**Q: L'outil fonctionne-t-il sur macOS ou Windows ?**
R: Non, l'outil est conçu spécifiquement pour Linux. Une adaptation serait nécessaire pour d'autres OS.

### Questions Techniques

**Q: Combien de temps prend un audit complet ?**
R: 
- Niveau 1 (léger): 15-30 minutes
- Niveau 2 (standard): 45-90 minutes  
- Niveau 3 (intensif): 1-3 heures
Dépend de la complexité de la cible et du réseau.

**Q: L'outil peut-il endommager les systèmes cibles ?**
R: Les tests sont conçus pour être non-destructifs. Cependant, certains scans intensifs peuvent surcharger des systèmes anciens ou mal configurés.

**Q: Comment réduire les risques de détection ?**
R: Utilisez le mode furtif, réduisez l'agressivité, ajoutez des délais, utilisez des proxies/VPN, et fragmentez les scans dans le temps.

**Q: Les APIs sont-elles obligatoires ?**
R: Non, l'outil fonctionne sans APIs mais avec des informations limitées. Les APIs enrichissent significativement les résultats.

### Questions de Configuration

**Q: Comment ajouter de nouveaux tests de vulnérabilités ?**
R: Créez un module dans `~/.redteam/modules/` et ajoutez l'appel dans la fonction `vulnerability_assessment()`.

**Q: Puis-je personnaliser les rapports ?**
R: Oui, modifiez les templates dans le répertoire `reporting/` ou créez vos propres hooks post-traitement.

**Q: Comment intégrer l'outil dans un pipeline CI/CD ?**
R: 
```bash
# Exemple Jenkins/GitLab CI
export TARGET_IP="$CI_TARGET"
export AGGRESSIVITY_LEVEL="1"
export OUTPUT_FORMAT="json"
./run_analyse_ip_precheck.sh --batch --no-interaction
```

### Résolution de Problèmes

**Q: "Permission denied" lors des scans raw socket**
R: Utilisez `sudo` ou configurez les capabilities : `sudo setcap cap_net_raw+ep $(which nmap)`

**Q: Les APIs retournent des erreurs 429 (Rate Limited)**
R: Activez le rate limiting : `export API_RATE_LIMIT=true` et augmentez les délais.

**Q: Le scan est très lent**
R: Augmentez le timing template (`-T4` ou `-T5`), réduisez le nombre de ports, ou utilisez des scans parallèles.

**Q: Certains outils ne sont pas trouvés**
R: Vérifiez votre PATH et réinstallez : `sudo apt install --reinstall nmap masscan nikto`

### Sécurité et Légalité

**Q: Comment m'assurer de la légalité de mes tests ?**
R: 
1. Obtenez une autorisation écrite
2. Définissez un scope précis  
3. Respectez les fenêtres de test
4. Documentez toutes vos actions
5. Consultez votre service juridique

**Q: L'outil laisse-t-il des traces sur les systèmes cibles ?**
R: Les scans réseau laissent des traces dans les logs système. Utilisez le mode furtif pour minimiser la détection.

**Q: Comment sécuriser les rapports générés ?**  
R: Chiffrez les rapports sensibles avec GPG, stockez-les sur des systèmes sécurisés, et appliquez une rétention de données appropriée.

---

**🎯 Cette documentation wiki complète devrait répondre à la majorité des questions et besoins d'utilisation de RedTeam IP Audit Tool. N'hésitez pas à contribuer pour l'améliorer !**