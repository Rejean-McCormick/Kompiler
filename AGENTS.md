<!-- koa-multilingual-v6-20261129:begin -->
> **Référence de développement multilingue :** [Architecture multilingue du dépôt](docs/MULTILINGUE_ARCHITECTURE.md). Elle décrit le fonctionnement cible achevé et prévaut sur les anciennes orientations linguistiques. Les [adaptations et vérifications du code](docs/CODE_A_METTRE_A_JOUR_MULTILINGUE.md) sont suivies séparément. Les états de version, preuves historiques, verrous et contrats d’exécution propriétaires restent inchangés.
<!-- koa-multilingual-v6-20261129:end -->

# Agent navigation — Kompiler

Ce fichier ajoute des consignes de navigation. Il ne remplace aucun contrat ni preuve propriétaire.

## Avant de modifier quoi que ce soit

1. Lire [`docs/ai/INDEX.md`](docs/ai/INDEX.md) et [`docs/ai/AI_CONTEXT.md`](docs/ai/AI_CONTEXT.md).
2. Identifier le fichier propriétaire de l’autorité, le profil adopté et le périmètre exact.
3. Ne jamais traiter une capture SmartDump comme un état de déploiement ou un commit vérifié.
4. Séparer observation, validation native, qualification indépendante, publication et activation.
5. Préserver sources, preuves, versions et sauvegardes; ne pas promouvoir les nouveaux résultats sans revue explicite.

**Périmètre spécifique :** Kompiler possède son protocole de contexte, ses adaptateurs de lecture et ses exports. Les sources Kristal et autres collections conservent autorité sémantique, provenance et droits.

**Vérifications pertinentes :**
- `kompiler capabilities`
- `kompiler validate examples/queries/education.json`
- `kompiler self-test`

Les règles historiques et consignes de portée plus étroite du dépôt priment sur cet index généré.
