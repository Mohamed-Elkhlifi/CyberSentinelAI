# CyberSentinel AI

## Workflow 02 – SOC Incident Management



**Documentation technique**



\- Version : 1.0

\- Date : 9 décembre 2026

\- Statut : Développé et tests fonctionnels réalisés



\---



## 1. Présentation générale



Le workflow SOC Incident Management est le deuxième workflow du projet CyberSentinel AI.



Son rôle est de faciliter la gestion des alertes de sécurité générées par le workflow SOC Event Ingestion.



Il permet de récupérer les alertes ouvertes depuis PostgreSQL, de produire un résumé de la situation de sécurité et de mettre à jour le statut des incidents.



## 2. Objectifs



Les principaux objectifs sont :



\- Récupérer les alertes de sécurité ouvertes.

\- Analyser les alertes disponibles.

\- Générer un résumé SOC.

\- Identifier les niveaux de sévérité.

\- Identifier les adresses IP les plus suspectes.

\- Valider les changements de statut des incidents.

\- Mettre à jour les incidents dans PostgreSQL.



## 3. Architecture du workflow



Le workflow contient deux branches principales.



### Branche A – Génération du résumé SOC



Manual Trigger  

→ Retrieve Security Alerts  

→ Generate SOC Summary



### Branche B – Gestion du statut des incidents



Manual Trigger  

→ Incident Input  

→ Validate Incident Status  

→ Update Incident Status



La branche de validation négative mène vers Build Validation Error.



## 4. Description des composants



### 4.1 Manual Trigger



Déclenche manuellement l'exécution du workflow.



Il permet de lancer les opérations de gestion des incidents et de génération du résumé SOC.



### 4.2 Retrieve Security Alerts



Ce nœud PostgreSQL récupère les alertes dont le statut est OPEN.



Requête SQL :



```sql

SELECT

&#x20;   id,

&#x20;   alert\_name,

&#x20;   severity,

&#x20;   source\_ip,

&#x20;   status,

&#x20;   created\_at

FROM public.security\_alerts

WHERE status = 'OPEN'

ORDER BY created\_at DESC;

```



Les résultats sont triés par date de création, du plus récent au plus ancien.



### 4.3 Generate SOC Summary



Ce nœud Code analyse les alertes récupérées.



Il génère notamment :



\- Le nombre total d'alertes ouvertes.

\- La répartition des alertes par niveau de sévérité.

\- Les adresses IP les plus suspectes.

\- L'adresse IP présentant le plus grand nombre d'alertes.

\- La date de génération du résumé.



Exemple de résultat obtenu lors d'un test :



```json

{

&#x20; "total\_open\_alerts": 10,

&#x20; "severity\_summary": {

&#x20;   "HIGH": 10,

&#x20;   "MEDIUM": 0,

&#x20;   "LOW": 0

&#x20; },

&#x20; "top\_suspicious\_ips": \[

&#x20;   {

&#x20;     "source\_ip": "192.168.1.50",

&#x20;     "alert\_count": 10

&#x20;   }

&#x20; ],

&#x20; "most\_suspicious\_ip": "192.168.1.50",

&#x20; "generated\_at": "2026-12-08T12:38:10.367Z"

}

```



### 4.4 Incident Input



Ce composant reçoit les informations nécessaires à la mise à jour d'un incident.



Les champs utilisés sont :



\- `incident\_id` : identifiant de l'incident.

\- `new\_status` : nouveau statut souhaité.



### 4.5 Validate Incident Status



Ce nœud IF vérifie que le statut demandé appartient à la liste des statuts autorisés :



\- OPEN

\- INVESTIGATING

\- RESOLVED



Expression utilisée :



```javascript

{{ \["OPEN", "INVESTIGATING", "RESOLVED"].includes($json.new\_status) }}

```



Si le statut est valide, l'exécution continue vers la mise à jour PostgreSQL.



Dans le cas contraire, le workflow dirige les données vers Build Validation Error.



### 4.6 Update Incident Status



Ce nœud PostgreSQL met à jour le statut de l'incident correspondant à son identifiant.



Requête SQL :



```sql

UPDATE public.security\_alerts

SET status = '{{ $json.new\_status }}'

WHERE id = {{ $json.incident\_id }}

RETURNING id, alert\_name, severity, source\_ip, status, created\_at;

```



La clause RETURNING permet de récupérer les informations de l'incident après sa modification.



### 4.7 Build Validation Error



Ce nœud construit un résultat d'erreur lorsque le statut fourni n'est pas autorisé.



Il permet d'éviter les mises à jour avec des valeurs non reconnues.



## 5. Base de données



Le workflow utilise la table PostgreSQL :



`public.security\_alerts`



Les principaux champs utilisés sont :



| Champ | Description |

|---|---|

| id | Identifiant unique |

| alert\_name | Nom de l'alerte |

| severity | Niveau de sévérité |

| source\_ip | Adresse IP concernée |

| status | Statut de l'incident |

| created\_at | Date de création |



Cette table est partagée avec le Workflow 01 – SOC Event Ingestion.



## 6. Tests fonctionnels



### Test T01 – Récupération des alertes ouvertes



Objectif : vérifier que le workflow récupère les alertes ayant le statut OPEN.



Résultat attendu : les alertes ouvertes sont retournées depuis PostgreSQL.



Statut : Réalisé.



### Test T02 – Génération du résumé SOC



Objectif : vérifier le calcul du nombre d'alertes, leur répartition par sévérité et l'identification des IP suspectes.



Résultat observé : génération d'un résumé contenant 10 alertes ouvertes dans un test.



Statut : Réalisé.



### Test T03 – Mise à jour d'un incident



Données de test :



\- Incident ID : 11

\- Nouveau statut : RESOLVED



Résultat attendu : mise à jour du statut de l'incident dans PostgreSQL.



Statut : Test effectué.



### Test T04 – Validation d'un statut invalide



Donnée de test :



\- Nouveau statut : CLOSED123



Résultat observé : le statut est rejeté et le workflow dirige l'exécution vers Build Validation Error.



Statut : Test effectué.



## 7. Sécurité et améliorations possibles



Plusieurs améliorations peuvent être envisagées pour renforcer le workflow :



\- Utiliser des requêtes SQL paramétrées pour éviter l'injection SQL.

\- Ajouter une authentification et un contrôle d'accès aux opérations de gestion des incidents.

\- Ajouter une journalisation des modifications de statut.

\- Ajouter un historique des actions effectuées sur chaque incident.

\- Intégrer des notifications automatiques pour les incidents critiques.

\- Ajouter un agent IA pour assister l'analyse et la priorisation des incidents.



## 8. Relation avec le Workflow 01



Les deux workflows ont des responsabilités distinctes mais complémentaires.



**Workflow 01 – SOC Event Ingestion**



Reçoit les événements de sécurité, les valide, détecte les comportements suspects et crée les alertes.



**Workflow 02 – SOC Incident Management**



Récupère les alertes créées, produit des résumés SOC et permet de gérer leur statut.



Les deux workflows utilisent PostgreSQL comme couche commune de persistance.



## 9. Conclusion



Le Workflow 02 constitue la partie gestion opérationnelle des incidents du projet CyberSentinel AI.



Il complète le mécanisme de détection du Workflow 01 en apportant des fonctionnalités de suivi, de synthèse et de gestion des alertes.



Cette architecture modulaire constitue une base pour développer un système de type Security Operations Center (SOC), avec des possibilités futures d'intégration d'agents IA, de notifications et de tableaux de bord.



\---



**Projet : CyberSentinel AI**  

**Module : SOC Incident Management**  

**Version documentaire : 1.0**


