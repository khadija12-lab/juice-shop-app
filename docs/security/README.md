# Security Testing - P4

## Objectif

Intégrer des tests de sécurité automatisés dans
le pipeline DevSecOps du projet OWASP Juice Shop.

## Périmètre

- DEV-10 : Analyse statique du code avec CodeQL.
- DEV-11 : Analyse des images avec Trivy.
- DEV-12 : Analyse dynamique avec OWASP ZAP.

## Environnement

- Ubuntu sous VMware Workstation
- Git et GitHub
- GitHub Actions
- Podman Rootless
- OWASP Juice Shop

## Architecture

Les trois workflows sont déclenchés automatiquement
selon les événements Git configurés.

CodeQL analyse le code source.
Trivy analyse les dépendances de l'image conteneur.
OWASP ZAP analyse l'application en fonctionnement.

## Résultats

| Outil | Résultat | Automatisation |
|---|---|---|
| CodeQL | 56 alertes | Réussie |
| Trivy | 122 résultats | Réussie |
| OWASP ZAP | 10 types d'alertes | Réussie |

## Documentation détaillée

- [DEV-10 - CodeQL](DEV-10-CodeQL.md)
- [DEV-11 - Trivy](DEV-11-Trivy.md)
- [DEV-12 - OWASP ZAP](DEV-12-OWASP-ZAP.md)

## Politique de sécurité

OWASP Juice Shop est une application volontairement
vulnérable destinée à l'apprentissage.

L'objectif est la détection, l'analyse et la
documentation des vulnérabilités, sans modifier
les challenges de sécurité de l'application.

Les résultats des scans ne constituent pas une
garantie d'absence de vulnérabilités.
