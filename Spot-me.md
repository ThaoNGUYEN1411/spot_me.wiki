# A project spot_me

Le projet sport me permet de géolocaliser des événement des bons plans des bonnes Tables pour les partager avec ma communauté. L'application s'adresse au grand public et qui utilisera majoritairement son téléphone portable. Cependant elle sera utilisable avec un ordinateur de bureau.

## Les utilisateurs fonctionnalité :
- Créer un compte utilisateur (visiteur)
- S'authentifier (Anonyme)
- Modifier mots de passe (spoter)
- Ajouter des spots (spoter)
- Modifier des spots (spoter)
- Supprimer des spots (spoter)
- Consulter ses proche spot
- Accéder spots des autre utilisateur (tous le monde)
- Ajouter des spots en favoris (spoter)
- Retrouver des spots favoris (spoter)

## Acteurs (rôles)
- Visiteur: un future utilisateur (prospect) qui n'a pas créer un compte
- Anonyme: un utilisateur qui enregistrer qui n'est pas encore authentifier 
- Membre (spoter): un utilisateur qui est authentifier et partager le spot

## Divers
- Persona: Utilisateur idéal avec son identité, culture, objectif ( entrer dans le site pour faire quoi) et frustrations
- Benchmark, 
- Gestion Project
- A partir le moment ou des fonctionnalité sont détaillées: maquettage, charte graphique (colleurs, iconographie, polices)

## Conception et modélisation de la base de données

### Dictionnaire des données

#### Entité : spot

|Atribut | Type | Longuer/précision | Obligatoire | Exemple |
|---    |:-:    |:-:    |:-:    |--:    |
| **Nom** | Texte | 200 | Oui | Bowling des dunes |
| Description | Text | 2000 | Non | un super bowling en famille |
|Image | Text | 41 | Non | vuhygyhnj-eeeq-tyta |
| **Latitude** | Décimal | 9,6 | Oui | 48.862725 |
| **Longtitude** | Décimal | 9,6 | Oui | 2.287592 |

### Modèle Conceptuel des Données (MCD)
![Capture d'écran 2024-07-25 142145](https://github.com/user-attachments/assets/9f35918d-9a34-4dfc-a712-3612ffcb15e8)

### Modèle Logique des Données Relationnel (MLD-R)
![image](https://github.com/user-attachments/assets/6f74ca88-f1ce-44a1-a1c6-764c1b622e4d)


### Modèle Physique des Données (MPD)
```sql
CREATE TABLE t_spots(
   spot_name VARCHAR(200),
   spot_lat DECIMAL(9,6),
   spot_lng DECIMAL(9,6),
   spot_desc VARCHAR(2000),
   spot_img VARCHAR(41),
   CONSTRAINT t_spots_pkey PRIMARY KEY(spot_name, spot_lat, spot_lng)
);
```
## Implementation de la base de données

### Script DDL de mise en place DB
```sql
DROP TABLE IF EXISTS t_spots;

CREATE TABLE t_spots(
	id_spot INT GENERATED ALWAYS AS IDENTITY,
   	spot_name VARCHAR(200),
   	spot_lat DECIMAL(9,6),
   	spot_lng DECIMAL(9,6),
   	spot_desc VARCHAR(2000),
   	spot_img VARCHAR(41),
   	CONSTRAINT t_spots_pkey PRIMARY KEY(id_spot),
   	CONSTRAINT t_spots_ukey UNIQUE (spot_name, spot_lat, spot_lng)
);
```

### Script DML d'initialisation des données

```sql
DELETE FROM t_spots ;

INSERT INTO  t_spots (spot_name, spot_lat, spot_lng, spot_desc) VALUES
	('cinéma Cinéscope Louvain-La-Neuve', 48.862725, 2.287592, 'super cinéma'),
	('Fifty Fitness', 48.784611, 2.328049, 'super salle de sports');
```



