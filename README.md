# Persée – Agent d’analyse comportementale réseau  
Projet développé en Python (Nmap, DevSecOps) pour détecter les anomalies réseau, analyser les variations comportementales et générer des rapports automatisés.

## Fonctionnalités principales
- Pipeline automatisé : Scan Nmap → Parsing → Snapshots → Diff → Alerting  
- Détection OS drift, TTL drift, vendor mismatch  
- Moteur d’analyse comportementale (classification, scoring, tendances)  
- Historique persistant (JSON)  
- Timeline graphique (matplotlib)  
- Dashboard HTML  
- CLI Linux : `persee scan | parse | compare | dashboard | history | host`  

## Technologies
Python, Bash, Linux, Nmap, JSON, matplotlib, HTML/CSS, DevSecOps

## Objectif
Fournir un outil léger d’observabilité réseau et d’analyse comportementale.
