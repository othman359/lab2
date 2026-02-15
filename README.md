etape 1,2,3,4,5 : 
<img width="1857" height="794" alt="Capture d&#39;écran 2026-02-15 134612" src="https://github.com/user-attachments/assets/75d9e146-0e50-4bd1-91ad-6ad5dc9c3f90" />
<img width="1919" height="1079" alt="Capture d&#39;écran 2026-02-15 134557" src="https://github.com/user-attachments/assets/d6e886cb-f8d1-4547-b54c-b20bbdba8859" />
<img width="1858" height="209" alt="Capture d&#39;écran 2026-02-15 134954" src="https://github.com/user-attachments/assets/4733f009-6f33-48c1-91e1-490677e64b32" />
scenario d'attaque : 
<img width="476" height="865" alt="Capture d&#39;écran 2026-02-15 135355" src="https://github.com/user-attachments/assets/a5f8186e-f13d-4461-b075-f2ef303fbacd" />
<img width="1919" height="1079" alt="Capture d&#39;écran 2026-02-15 135412" src="https://github.com/user-attachments/assets/46f2b3f5-32c7-4f4c-b036-473764550c0b" />
<img width="1919" height="1079" alt="Capture d&#39;écran 2026-02-15 135638" src="https://github.com/user-attachments/assets/9b7662de-d33d-481d-8274-a665e96785b7" />

etape 6 : 
Sandboxing des applications : Chaque application fonctionne dans son propre environnement isolé (bac à sable), avec son propre identifiant utilisateur. Elle ne peut pas accéder aux données des autres apps sans autorisation explicite.
Modèle de permissions : Les applications doivent demander l'accès aux ressources sensibles (caméra, contacts, localisation). L'utilisateur accorde ou refuse ces permissions, contrôlant ainsi ce que chaque app peut faire.
Isolation et intégrité du système : Android vérifie au démarrage que le système n'a pas été modifié (verified boot). Les partitions système sont en lecture seule pour empêcher toute altération non autorisée.
Chiffrement : Les données utilisateur sont chiffrées, protégeant les informations même si l'appareil est perdu ou volé.
Mises à jour de sécurité : Correctifs réguliers pour combler les vulnérabilités découvertes.
Verified Boot : Chaîne de confiance qui vérifie chaque étape du démarrage, de la puce au système d'exploitation.


etape 7 : 
<img width="1227" height="135" alt="Capture d&#39;écran 2026-02-15 141520" src="https://github.com/user-attachments/assets/9488c274-248a-4944-8d84-77c0ae1942cf" /> ( Les émulateurs Android n'implémentent pas toujours toutes les propriétés matérielles des vrais appareils)



RAPPORT D'ANALYSE : ROOTING ET SÉCURITÉ ANDROID 

DEFINITION DU ROOTING :
Le rooting est le processus qui permet d'obtenir des privilèges super utilisateur (root) sur un appareil Android, contournant ainsi les restrictions imposées par le fabricant. Cette élévation de privilèges donne un accès complet à toutes les partitions système, y compris celles normalement protégées en lecture seule. Technique courante chez les utilisateurs avancés pour personnaliser leur appareil, le rooting est également exploité par des logiciels malveillants pour prendre le contrôle total du système. En brisant le modèle de sécurité Android, le rooting expose l'appareil à des risques majeurs tout en offrant des capacités étendues de test et d'analyse pour les professionnels de la sécurité
SCHÉMA SIMPLE : VERIFIED BOOT / AVB (CHAÎNE DE CONFIANCE) :
BOOT ROM (Matériel)
    │
    ▼
┌─────────────────┐
│  Bootloader     │ ← Vérifié par la Boot ROM
│  (Amorçage)     │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│  Partition Boot │ ← Vérifiée par le Bootloader
│  (Noyau)        │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│  Partition      │ ← Vérifiée par le noyau
│  Système        │
└─────────────────┘
    │
    ▼
┌─────────────────┐
│  Applications   │ ← Isolées par sandboxing
│  Utilisateur    │
└─────────────────┘
RISQUES ET MESURES DÉFENSIVES
#	Risque	Mesure défensive
1	Prise de contrôle totale : Un malware rooté peut tout faire (lire messages, activer micro, etc.)	Vérification d'intégrité : Utiliser SafetyNet/Play Integrity pour détecter les modifications système
2	Contournement des permissions : Plus besoin d'autorisations utilisateur pour accéder aux données sensibles	Détection root : Implémenter des contrôles dans l'application (RootBeer, détection de binaires su)
3	Installation de malware système : Injection de code malveillant dans les partitions système	Attestation à distance : Vérifier l'état de l'appareil auprès d'un serveur de confiance

MASVS : 2 EXIGENCES RÉSUMÉES : 

Exigence	Description	Lien avec le rooting
MASVS-RESTRICTION-1	L'application doit détecter si l'appareil est rooté ou jailbreaké et adapter son comportement (refus de fonctionnement, limitation des fonctionnalités)	Un appareil rooté ne respecte plus l'intégrité du système d'exploitation
MASVS-STORAGE-13	Les clés cryptographiques doivent être stockées dans un environnement sécurisé matériellement (Android Keystore, TEE)	Le rooting compromet les mécanismes logiciels de protection des clés
FICHE ENVIRONNEMENT
Elément	Valeur
Système hôte	Windows 11
Processeur	Intel Core i7 (8e génération)
RAM	16 Go
Espace disque	D: 86,6 Go libres / 146 Go
Android SDK	Version 36.3.10
Émulateur	Pixel (API 33 - Android 13)
Image système	google_apis/x86_64
ADB version	36.3.10
Date des tests	Février 2026






