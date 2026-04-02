# 🗄️ Portfolio DBA Oracle 19c

![Oracle](https://img.shields.io/badge/Oracle-19c-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![Linux](https://img.shields.io/badge/Oracle_Linux-8-DD4814?style=for-the-badge&logo=linux&logoColor=white)
![ASM](https://img.shields.io/badge/ASM-Grid_Infrastructure-1F3864?style=for-the-badge)
![RMAN](https://img.shields.io/badge/RMAN-Backup_%26_Recovery-2E74B5?style=for-the-badge)
![SQL](https://img.shields.io/badge/SQL%2FPLSQL-Oracle-4479A1?style=for-the-badge)

> Documentation technique complète de l'installation, configuration et administration d'Oracle 19c avec ASM + Grid Infrastructure sur Oracle Linux 8 — réalisée en environnement de laboratoire standalone.

---

## 🧰 Stack technique

| Composant | Version / Détail |
|---|---|
| **Système d'exploitation** | Oracle Linux 8 (OL8) |
| **Base de données** | Oracle Database 19c (19.3.0) |
| **Grid Infrastructure** | Oracle Grid 19c — mode Oracle Restart (standalone) |
| **Stockage** | ASM — 6 disques NVMe — Diskgroups : +DATA, +FRA, +RECO |
| **Langage** | SQL / PL-SQL |
| **Sauvegarde** | RMAN (Recovery Manager) |

---

## 📂 Structure du portfolio

```
Porfolio_Oracle/
│
├── Module01_Installation/
│   ├── README.md
│   └── Module01_ASM_Grid_19c.docx
│
├── Module02_ARCHIVELOG_RMAN/
│   ├── README.md
│   └── Module02_ARCHIVELOG_RMAN.docx
│
├── Module03_Backup_RMAN/
│   ├── README.md
│   └── Module03_Backup_RMAN.docx          (en cours)
│
├── Module04_Restauration_Recovery/
│   ├── README.md
│   └── Module04_Restauration.docx         (en cours)
│
├── Module05_Scripts_Automatises/
│   ├── README.md
│   └── backup_rman.sh                     (en cours)
│
├── Module06_Codes_Erreur/
│   ├── README.md
│   └── Module06_Codes_Erreur.docx
│
└── README.md  ← vous êtes ici
```

---

## 📋 Modules

### ✅ Module 01 — Installation ASM + Grid Infrastructure 19c
> Prérequis OS, configuration réseau, groupes/utilisateurs Oracle, ASM, disques NVMe, Grid Infrastructure, DBMS 19c, vérifications post-installation.

**Compétences démontrées :** configuration kernel Linux, ASMLib, partitionnement NVMe, installation Grid silencieuse, validation SYSASM.

📄 [Voir le document](./Module01_Installation/Module01_ASM_Grid_19c.docx)

---

### ✅ Module 02 — Activation ARCHIVELOG + Configuration FRA
> Passage en mode ARCHIVELOG, configuration de la Fast Recovery Area sur +FRA, surveillance de l'espace, enregistrement dans oratab.

**Compétences démontrées :** gestion des modes de base Oracle, configuration RMAN de base, monitoring v$recovery_file_dest.

📄 [Voir le document](./Module02_ARCHIVELOG_RMAN/Module02_ARCHIVELOG_RMAN.docx)

---

### 🔄 Module 03 — Backup RMAN complet
> Sauvegarde full et incrémentale vers +RECO, catalogue RMAN, vérification des backups, politique de rétention.

**Compétences démontrées :** stratégie de sauvegarde Oracle, RMAN full/incremental, gestion des archivelog.

📄 *En cours de rédaction*

---

### 🔄 Module 04 — Restauration & Point-in-Time Recovery
> Scénarios de restauration complets : perte de datafile, corruption, PITR, restauration depuis RMAN.

**Compétences démontrées :** diagnostic de pannes, procédures de recovery Oracle, gestion des SCN.

📄 *En cours de rédaction*

---

### 🔄 Module 05 — Scripts automatisés
> Scripts shell de sauvegarde RMAN, planification crontab, gestion des logs et alertes.

**Compétences démontrées :** automatisation DBA, scripting shell, gestion proactive.

📄 *En cours de rédaction*

---

### ✅ Module 06 — Codes d'erreur & Résolutions
> Référence terrain des erreurs rencontrées lors de l'installation et la configuration : INS-*, CLSRSC-*, ORA-15*, PRVF-*.

**Compétences démontrées :** diagnostic, résolution de problèmes, expérience terrain.

📄 [Voir le document](./Module06_Codes_Erreur/Module06_Codes_Erreur.docx)

---

## 🎯 Objectifs et compétences couvertes

```
✔  Installation Oracle Grid Infrastructure 19c en mode standalone
✔  Configuration ASM avec diskgroups redondants (NORMAL redundancy)
✔  Gestion des utilisateurs et groupes Oracle sur Linux
✔  Activation et supervision du mode ARCHIVELOG
✔  Sauvegarde et restauration avec RMAN
✔  Diagnostic et résolution d'erreurs Oracle
✔  Scripting shell pour automatisation DBA
✔  Requêtes de monitoring SQL (v$asm_*, v$recovery_*)
```

---

## 📬 Contact

> Ce portfolio est en cours de développement actif.
> N'hésitez pas à ouvrir une **Issue** ou à me contacter directement pour toute question technique.

---

*Réalisé sur Oracle Linux 8 — Environnement de laboratoire VMware*
