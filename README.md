# Labo-hybride - zerotrust-microsoft
Architecture Infrastructure Hybride Zero Trust complète déployée sur 8 Go de RAM : Active Directory, Entra ID, Entra Cloud Sync, PIM, Accès Conditionnel, Intune MDM et Defender XDR.
# Architecture Hybride Zero Trust - Microsoft Entra ID, PIM, Intune et Defender XDR

![Environnement](https://img.shields.io/badge/Environnement-Hybride_AD_%26_Entra_ID-0078D4?style=flat-square)
![Sécurité](https://img.shields.io/badge/Sécurité-Zero_Trust_%7C_PIM_%7C_Defender-107C10?style=flat-square)
![Certifications](https://img.shields.io/badge/Certifications-AZ--104_%7C_SC--500_%7C_SC--300_%7C_SC--200_%7C_SC--100-5C2D91?style=flat-square)



Ce dépôt documente la conception, le déploiement chronologique et la validation de bout en bout d'une **infrastructure hybride Zero Trust** réalisée sur une station de travail physique contrainte à **8 Go de RAM** (Intel Core i5-8365U, SSD 238 Go) grâce à une optimisation fine des ressources sous VMware Workstation Pro.

---

## 📄 Documentation technique complète

👉 **[Télécharger ou consulter le guide complet (PDF - v5.0)](Documentation_Complete_Lab_Hybride_ZeroTrust_v5.0.pdf)**  
*Guide chronologique reproductible incluant le schéma logique d'architecture, les scripts PowerShell sécurisés (sans exposition de mots de passe), les configurations pas à pas et 10 captures d'écran de validation.*

---

## 1. Objectifs du laboratoire

* **Maîtriser l'intégration hybride :** Interconnecter un annuaire local Active Directory Domain Services (`lab.local`) avec un tenant Microsoft Entra ID P2 / Microsoft 365 E5 via **Microsoft Entra Cloud Sync** (`OU=HybridUsers`).
* **Appliquer le modèle Zero Trust :** Éliminer les privilèges permanents avec **Privileged Identity Management (PIM)** et imposer des contrôles d'accès adaptatifs (MFA, blocage des protocoles hérités, géorestriction et conformité des terminaux).
* **Automatiser via PowerShell :** Déployer les rôles serveurs, la configuration réseau statique, les objets Active Directory et le *Service Connection Point* (SCP) par scripts reproductibles.
* **Valider la conformité et la détection EDR/XDR :** Enrôler un poste Windows 11 dans **Microsoft Intune MDM** (`COMP01`), intégrer le capteur **Microsoft Defender for Endpoint** (`Sense`) et mener une investigation SOC complète sur une simulation contrôlée.

---

## 2. Topologie et plan d'adressage

L'infrastructure repose sur un réseau virtuel isolé VMware NAT (`VMnet8` - `172.16.10.0/24`, passerelle `172.16.10.2`) :

```text
[ Poste Hôte Physique : Intel Core i5-8365U | 8 Go RAM | SSD 238 Go - VMware Workstation Pro ]
   └── Réseau Virtuel NAT : VMnet8 (172.16.10.0/24 | Passerelle : 172.16.10.2)
        ├── DC01 (172.16.10.10)     : Windows Server 2022 Core - AD DS (lab.local), DNS, OU=HybridUsers (1 536 Mo RAM)
        ├── SYNC01 (172.16.10.15)   : Windows Server 2022 Desktop - Passerelle Entra Cloud Sync + gMSA (2 048 Mo RAM)
        └── CLIENT01 (172.16.10.20) : Windows 11 Pro x64 + vTPM - Poste hybride, Intune MDM, Capteur EDR (2 560 Mo RAM)
                    │
                    ▼  (Flux HTTPS sortants chiffrés TLS / Port 443)
[ Cloud Microsoft : Tenant Entra ID P2 et Microsoft 365 E5 ]
   ├── Gouvernance IAM      : Entra Cloud Sync (PHS) + Privileged Identity Management (PIM JIT) + Break-Glass Account
   ├── Accès Conditionnel   : 4 Stratégies actives (CA01 MFA Admin, CA02 Legacy Auth, CA03 Canada, CA04 Conformité Intune)
   ├── Gestion Endpoints    : Microsoft Intune MDM + Stratégie de conformité (COMP01)
   └── Détection et SOC      : Microsoft Defender XDR / Defender for Endpoint P2 (Capteur Sense)
```

| Machine / Réseau | Système d'exploitation | Adresse IPv4 | RAM allouée | Mode d'exploitation |
| :--- | :--- | :--- | :--- | :--- |
| **`DC01`** | Windows Server 2022 Core | `172.16.10.10` | **1 536 Mo** | Actif en permanence (~1,5 Go consommés) |
| **`SYNC01`** | Windows Server 2022 Desktop | `172.16.10.15` | **2 048 Mo** | Démarré uniquement lors des synchronisations |
| **`CLIENT01`** | Windows 11 Pro x64 + vTPM | `172.16.10.20` | **2 560 Mo** | Actif avec `DC01` (~4,0 Go RAM cumulés) |

---

## 3. Réalisations chronologiques (Phases 1 à 8)

1. **Optimisation matérielle et VMware (Phase 1) :** Paramétrage `.vmx` (`mainMem.useNamedFile = "FALSE"`, partage transparent de pages mémoire) permettant d'exploiter l'environnement sur 8 Go de RAM sans saturation disque.
2. **Déploiement On-Premises `DC01` (Phase 2) :** Promotion du contrôleur de domaine `lab.local`, configuration du redirecteur DNS (`1.1.1.1`), ajout du suffixe UPN routable et création de `OU=HybridUsers` via PowerShell.
3. **Intégration Hybride `SYNC01` (Phase 3) :** Séparation des rôles serveurs, déploiement de l'agent **Microsoft Entra Cloud Sync** avec compte de service géré de groupe (`gMSA`), filtrage sur `OU=HybridUsers` et activation de *Password Hash Sync*.
4. **Poste client `CLIENT01` et Gouvernance PIM (Phase 4) :** Jonction au domaine `lab.local`, enregistrement dans Entra ID et configuration de **Privileged Identity Management (PIM)** pour le rôle *Security Administrator* (élévation JIT limitée à 1h, MFA Authenticator et justification obligatoire).
5. **Durcissement Zero Trust - Accès Conditionnel (Phase 5) :** Désactivation des *Security Defaults* et mise en œuvre de 4 règles ciblées (`CA01` MFA Portails Admin, `CA02` blocage de l'authentification héritée, `CA03` géorestriction au Canada via *Named Locations*, `CA04` exigence de conformité Intune) avec exclusion d'un compte de secours (*Break-Glass*) et validation via *What If*.
6. **Conformité des terminaux sous Intune MDM (Phase 6) :** Activation de l'inscription automatique MDM et déploiement de la stratégie **`COMP01`** vérifiant l'activation du Pare-feu Windows, du module TPM, de l'Antivirus et de Microsoft Defender.
7. **Détection et réponse aux incidents sous Defender XDR (Phase 7) :** Intégration du capteur EDR (`Sense`), découverte réseau de `DC01.lab.local`, exécution d'une simulation contrôlée **EICAR** via PowerShell, analyse de l'arbre d'exécution (*Process Tree*) et qualification/clôture SOC (*True Positive - Security Testing*).

---

## 4. Alignement certifications Microsoft

* **SC-100 :** *Microsoft Certified: Cybersecurity Architect Expert*
* **SC-300 :** *Microsoft Certified: Identity and Access Administrator Associate*
* **SC-200 :** *Microsoft Certified: Security Operations Analyst Associate*

---

## Auteur

**Emmanuel Djouffa** - Analyste TI | Administrateur Systèmes Cloud (Azure, M365) et GIA / IAM
