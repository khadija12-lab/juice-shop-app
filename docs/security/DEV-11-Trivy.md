# DEV-11 - Analyse des images avec Trivy

## 1. Objectif

Identifier les vulnérabilités présentes dans
l'image conteneur de OWASP Juice Shop.

L'analyse couvre le système d'exploitation
et les dépendances applicatives installées.

## 2. Outils utilisés

- Podman 5.7.0
- Trivy 0.77.0
- GitHub Actions
- Image de base Debian 13.8

## 3. Construction de l'image

```bash
podman build \
  --build-arg BUILD_DATE="$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --build-arg VCS_REF="$(git rev-parse --short HEAD)" \
  -t juice-shop:local .
```

## 4. Export de l'image

```bash
mkdir -p ~/devsecops-backup

podman save --format docker-archive \
  -o ~/devsecops-backup/juice-shop-local.tar \
  localhost/juice-shop:local
```

## 5. Analyse locale

```bash
mkdir -p docs/security

trivy image \
  --input ~/devsecops-backup/juice-shop-local.tar \
  --scanners vuln \
  --format table \
  --output docs/security/rapport-trivy.txt
```

## 6. Résultats

Date : 04/12/2026

| Sévérité | Debian | Node.js | Total |
|---|---:|---:|---:|
| Critical | 0 | 7 | 7 |
| High | 2 | 32 | 34 |
| Medium | 36 | 23 | 59 |
| Low | 19 | 3 | 22 |
| Total | 57 | 65 | 122 |

Ces résultats représentent des vulnérabilités
signalées et non nécessairement des CVE uniques.

## 7. Exemples de vulnérabilités

| Package | Identifiant | Sévérité |
|---|---|---|
| crypto-js | CVE-2023-46233 | Critical |
| jsonwebtoken | CVE-2015-9235 | Critical |
| lodash | CVE-2019-10744 | Critical |
| marsdb | GHSA-5mrr-rgp6-x4gr | Critical |

## 8. Automatisation

Workflow :
.github/workflows/trivy-scan.yml

Étapes :

1. Installation de Podman et Trivy.
2. Construction de l'image.
3. Export de l'image au format TAR.
4. Analyse des vulnérabilités.
5. Génération du rapport TXT.
6. Publication du rapport comme Artifact.

Le paramètre --exit-code 0 permet de signaler
les vulnérabilités sans bloquer le pipeline.

Cette politique de détection non bloquante
reste à valider avec l'équipe.

## 9. Problèmes rencontrés et solutions

- Configuration initiale des SubUID et SubGID.
- Correction du chevauchement des plages UID/GID.
- Utilisation d'une archive TAR pour analyser
  l'image construite avec Podman.

## 10. Preuve de validation

Commit : bd2425099

GitHub Actions :
https://github.com/salmakhallouki/juice-shop-app/actions/runs/47327788888

Statut : Success.
Durée totale : 2 minutes et 42 secondes.

Artifact : trivy-security-report.

## 11. Conclusion

Les analyses locale et automatisée ont signalé
122 résultats avec la même répartition par sévérité.

Aucune correction automatique des dépendances
vulnérables n'a été appliquée.
