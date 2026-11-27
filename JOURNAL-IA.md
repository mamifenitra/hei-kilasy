# Journal IA — Kilasy C1 (pénalité de retard)

Outil utilisé : Claude (claude.ai), terminal zsh + Intellij IDE

## Changement : pénalité de retard (−10 % par jour entamé, plafond −50 %)

### Échange 1 — 04:05
Demande : erreur au lancement de `mvn spring-boot:run`
(« authentification par mot de passe échouée pour l'utilisateur kilasy »).
Proposition : un PostgreSQL local occupait déjà le port 5432, donc l'appli
ne parlait pas au conteneur Docker. Arrêter le service local
(`sudo systemctl stop postgresql`) puis relancer Docker Compose.
Décision : gardé.
Pourquoi : `ss -ltnp` a confirmé qu'un processus postgres local écoutait
sur 5432 et la colonne PORTS du conteneur était vide.
Vérification : `curl /students/1/transcript` renvoie le relevé d'Alice. OK.

### Échange 2 — 04:12
Demande : trouver où la note est calculée (grep, puis lecture de
SubmissionController, GradeReport, CsvExport, schema.sql).
Proposition : la note est recalculée à chaque lecture à partir de
`raw_points`, en quatre endroits (get, grade, GradeReport, CsvExport),
avec des arrondis différents : `Math.round` / `HALF_UP` ailleurs, mais
`Math.floor` dans le CSV.
Décision : gardé.
Pourquoi : [écris ici ce que tu as constaté dans le code]. Sans correction,
le CSV et le relevé auraient pu diverger de 0,1 pour une même note.
Vérification : [relecture des 4 endroits dans le code].

### Échange 3 — 04:2x
Demande : quelle solution est la plus efficace ?
Proposition : une seule méthode `penalizedGrade` dans `GradeReport`,
appelée par les trois fichiers.
Décision : gardé.
Pourquoi : la règle est écrite une seule fois, ce qui garantit la même
note partout, sans nouvelle classe (la consigne interdit de réorganiser).
Alternatives écartées : dupliquer la formule dans chaque fichier (risque
d'oubli), calcul en SQL (modifie le schéma), stocker la note pénalisée
(migration des données).
Vérification : [à compléter après les tests].

### Échange 4 — 04:3x
Demande : code de la modification dans chaque fichier.
Proposition : `penalizedGrade(raw, max, deadline, submittedAt)` avec
jours de retard = `ChronoUnit.DAYS.between(deadline, jour de soumission)`,
pénalité = min(10 % × jours, 50 %), note jamais négative.
Décision : gardé [ou : gardé, avec une correction — précise laquelle].
Pourquoi : cohérent avec le champ `late` existant (retard = après le jour
de l'échéance). [Ton avis sur l'interprétation de « jour entamé ».]
Vérification : [résultats des 4 cas : 16 / 14,4 / 11,2 / 8, cohérence entre
GET /submissions/{id}, relevé et CSV, cas 0 point].

## Bilan
- Fichiers modifiés : GradeReport.java, SubmissionController.java, CsvExport.java
- Changement de comportement : le CSV arrondit désormais comme le reste
  (avant : arrondi vers le bas).