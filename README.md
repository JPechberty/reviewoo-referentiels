# Catalogue officiel Reviewoo — BTS SIO SLAM

Compétences et parcours utilisés par [Reviewoo](https://github.com/studoo-app/reviewoo), l'outil
d'auto-audit formatif de dépôts d'étudiants. Ce dépôt ne contient que des fichiers YAML : il se maintient
à son rythme, sans nouvelle version du moteur.

- **Public** : étudiants de 1re année de BTS SIO, option SLAM.
- **Langages** : PHP et Java.
- **Contenu** : 28 compétences testables (27 en PHP, 18 en Java) et un parcours, `bts-sio1-s2`, aligné
  sur le programme du 2e semestre et sur le socle algorithmique du 1er.

## Utiliser ce catalogue

Dans Reviewoo (version 0.7.0 ou plus récente, voir `moteur_min` dans `catalogue.yaml`) :

- **Interface web** : *Réglages → Catalogue*, source « Dépôt GitHub », URL de ce dépôt et branche `main`
  (préremplies), puis **Télécharger**. **Mettre à jour** récupère plus tard les derniers changements de la
  branche.
- **CLI** :

  ```bash
  reviewoo catalogue source --depot https://github.com/studoo-app/reviewoo-referentiels --branche main
  reviewoo catalogue telecharger
  reviewoo referentiel list
  ```

Reviewoo valide le catalogue avant de l'installer : une version invalide n'est jamais chargée, la
précédente reste en place. Chaque audit garde la trace du catalogue utilisé (URL, branche, SHA du commit).

## Organisation

```text
catalogue.yaml                       # identité du catalogue, moteur minimal, niveau par défaut, domaines
competences/<id>/competence.yaml     # une compétence : contrat, aspects testés, cibles
parcours/<id>.yaml                   # un parcours : compétences proposées et leurs poids
```

- Le dossier d'une compétence et le nom d'un fichier de parcours portent **exactement** son identifiant.
- Identifiants : minuscules, chiffres, `.`, `_`, `-` ; une compétence est préfixée par son domaine
  (`algo-`, `poo-`, `qualite-`, `data-`, `web-`, `archi-`, `secu-`), qui donne son groupe dans le
  formulaire (libellés dans `catalogue.yaml`, rubrique `domaines`).
- Tout champ inconnu est refusé : une faute de frappe bloque le chargement au lieu d'être ignorée.
- Le format détaillé (schémas, limites, validation) est décrit dans la documentation de Reviewoo,
  `documentation/04-manifestes.md`.

## Contribuer

Toute modification passe par une **pull request** : la CI valide le catalogue avec le moteur
(`reviewoo catalogue valider .`) avant fusion, car Reviewoo suit la branche `main` telle quelle.

Pour essayer une modification avant de la proposer : cloner ce dépôt, puis dans Reviewoo choisir la
source **« Dossier local »** avec le chemin du clone, et **Recharger** après chaque modification.

### Écrire une compétence

Une bonne compétence est :

- **testable par l'exécution** : un test automatisé peut observer qu'elle est maîtrisée en appelant le
  code de l'étudiant. « Le code est lisible » ou « le diagramme UML est juste » ne le sont pas ;
- **à la bonne granularité** : une notion évaluée d'un bloc, déclinable en 2 à 4 scénarios ;
- **indépendante d'un sujet de TP** : « encapsulation », pas « classe Livre du TP 3 ».

**Aspects** (`test.aspects`, 2 à 4) : chacun devient un fichier de test avec un seul cas, généré par le
modèle et exécuté dans un conteneur. Sa `cible` décrit un **comportement observable** :

| À éviter | À préférer |
|---|---|
| « Bonne utilisation de l'héritage » | « Une instance fille est utilisable partout où le parent est attendu. » |
| « Les erreurs sont gérées » | « Une valeur invalide passée au constructeur lève une exception explicite. » |
| « Le code est sécurisé » | « Une saisie contenant `' OR 1=1 --` ne modifie pas le résultat de la requête. » |

Contraintes d'exécution : pas de réseau ni de service externe (bases en mémoire : SQLite par PDO en PHP,
H2 en Java) ; clone en lecture seule ; un aspect = un seul cas de test ; aspects valables dans chaque
langage de la compétence. Poids des aspects : 2 sur l'aspect central, 1 sur les autres.

**Contrat** (`contrat_detection`, schéma `reviewoo/competence/v4`) : il dit au modèle ce que la
compétence recouvre. L'**intention pédagogique** est affichée à l'étudiant dans le formulaire ; les
**critères** guident le choix du code à tester ; les **preuves d'implémentation** et **contre-indices**
visent les tests, et les contre-indices sont lus par l'étudiant dans « Pour progresser ».

- Les critères d'inclusion décrivent **le contexte qui rend la compétence applicable**, jamais la bonne
  pratique (« une classe qui porte un état », pas « des attributs privés »).
- Un critère se juge **à partir d'un seul fichier**.
- Les exclusions nomment les **faux amis concrets** (`extends Exception`, classe de test, mot présent
  seulement dans un commentaire).
- Les contre-indices sont écrits **à la forme neutre**, comme une situation à éviter, sans jugement.
- Des phrases courtes et factuelles, 200 caractères au plus (300 pour l'intention), cinq éléments au plus
  par liste.

### Écrire un parcours

- `langages` : chaque compétence citée doit en couvrir au moins un ; une compétence qui ne couvre pas le
  langage d'un audit est omise.
- Poids entiers et positifs, échelle courte : 1 (acquis à contrôler), 2 (attendu), 3 (cœur du parcours).
- L'identifiant du parcours est le **niveau** que l'étudiant choisit ; le parcours est la liste qu'il
  coche dans le formulaire.

### Révisions

Chaque audit enregistre la révision et l'empreinte du parcours utilisé, et le SHA du catalogue.

- Incrémenter la `revision` d'une **compétence** à chaque modification de son contenu (contrat, aspects,
  cibles, langages), même mineure.
- Incrémenter celle d'un **parcours** quand ses compétences, ses poids ou ses langages changent.
- Ne jamais réutiliser un identifiant supprimé pour une autre notion : l'historique des audits le cite.
- Les `id` d'aspect sont stables : ils apparaissent dans les noms des fichiers de test générés.

### Liste de relecture

- [ ] La notion est testable par l'exécution, sans réseau, sans modifier le clone.
- [ ] 2 à 4 aspects, chacun un comportement observable et un seul cas de test.
- [ ] Critères d'inclusion : le contexte, pas la bonne pratique ; chacun se juge à partir d'un seul
      fichier ; exclusions concrètes.
- [ ] Contre-indices à la forme neutre.
- [ ] Aspects et contrat valables dans chaque langage de la compétence.
- [ ] Identifiants stables, dossiers et fichiers nommés comme leur `id`.
- [ ] `revision` incrémentée pour tout contenu modifié.
- [ ] Essayé en « Dossier local » : `reviewoo referentiel show <parcours>` passe, et un audit d'essai a
      été lu (« Code examiné » désigne le bon code).

## Licence

À préciser (le moteur est sous licence Apache 2.0 ; le nom « Reviewoo » et son logo restent réservés).
