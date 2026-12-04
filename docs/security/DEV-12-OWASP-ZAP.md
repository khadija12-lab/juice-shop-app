# DEV-12 - Analyse DAST avec OWASP ZAP

## 1. Objectif

Analyser la sécurité de OWASP Juice Shop pendant
son exécution à l'aide de OWASP ZAP.

## 2. Outils utilisés

- OWASP ZAP 2.17.1
- Podman Rootless
- GitHub Actions
- ZAP Baseline Scan

## 3. Préparation de l'environnement

Création d'un réseau dédié aux tests :

```bash
podman network create security-lab
```

Démarrage de Juice Shop :

```bash
podman run -d \
  --name juice-shop-security \
  --network security-lab \
  -p 127.0.0.1:3000:3000 \
  localhost/juice-shop:local
```

Vérification de la disponibilité :

```bash
curl -I http://127.0.0.1:3000
```

Résultat : HTTP/1.1 200 OK.

## 4. Installation de ZAP

```bash
podman pull ghcr.io/zaproxy/zaproxy:stable
```

## 5. Exécution du scan local

```bash
mkdir -p ~/security-reports/zap
cd ~/security-reports/zap

podman run --rm \
  --network security-lab \
  --userns=keep-id:uid=1000,gid=1000 \
  --user zap \
  -v "$PWD:/zap/wrk:rw" \
  ghcr.io/zaproxy/zaproxy:stable \
  zap-baseline.py \
  -t http://juice-shop-security:3000 \
  -r rapport-zap.html \
  -J rapport-zap.json
```

## 6. Résultats du scan local

Date : 04/12/2026

- URLs explorées : 95
- PASS : 61
- WARN : 7
- FAIL : 0
- Exit code : 2

Le code 2 indique la présence de warnings
sans règle classée FAIL.

## 7. Comparaison des rapports local et CI

| Sévérité | Local | CI |
|---|---:|---:|
| High | 0 | 0 |
| Medium | 2 | 2 |
| Low | 4 | 4 |
| Informational | 4 | 4 |
| Total | 10 | 10 |

Les rapports présentent les mêmes types
d'alertes et niveaux de risque.

Les nombres d'instances et les ressources
explorées peuvent cependant différer.

Les 7 WARN représentent des règles signalées
dans le terminal, tandis que les rapports
distinguent 10 types d'alertes.

## 8. Alertes identifiées

### Medium

- Content Security Policy Header Not Set.
- Cross-Domain Misconfiguration.

### Low

- Cross-Origin-Embedder-Policy Header Missing
  or Invalid.
- Cross-Origin-Opener-Policy Header Missing
  or Invalid.
- Dangerous JS Functions.
- Deprecated Feature Policy Header Set.

### Informational

- Modern Web Application.
- Non-Storable Content.
- Storable and Cacheable Content.
- Storable but Non-Cacheable Content.

## 9. Automatisation

Workflow :
.github/workflows/zap-scan.yml

Étapes :

1. Construction de l'image avec Podman.
2. Création du réseau de sécurité.
3. Démarrage de Juice Shop.
4. Vérification HTTP de l'application.
5. Exécution du Baseline Scan.
6. Publication des rapports HTML et JSON.
7. Nettoyage des conteneurs et du réseau.

## 10. Problèmes rencontrés et solutions

### Problème UID/GID

Chevauchement initial des plages SubUID et SubGID
sur la machine Ubuntu.

Solution : nettoyage des anciens mappings
et conservation des plages du compte actif.

### Problème de permissions dans GitHub Actions

Erreur :

PermissionError: [Errno 13] Permission denied:
'/home/zap/zap.yaml'

Le processus ZAP utilisait un identifiant
utilisateur différent de celui attendu
dans le conteneur.

Solution :

--userns=keep-id:uid=1000,gid=1000
--user zap

Cette configuration a permis l'exécution
du scan et la génération des rapports.

## 11. Preuve de validation

Commit : e59b262

GitHub Actions :
https://github.com/salmakhallouki/juice-shop-app/actions/runs/47338331002

Exécution : OWASP ZAP DAST Scan #2.

Statut : Success.
Durée : 5 minutes et 14 secondes.

Artifact : zap-security-report.

Rapports :

- rapport-zap.html
- rapport-zap.json

## 12. Politique et limites

Les codes de sortie 0 et 2 sont acceptés
par le workflow.

Les autres codes provoquent un échec du job.

Cette politique reste à valider avec l'équipe.

Le Baseline Scan repose principalement sur
une exploration et une analyse passive.

L'absence d'alertes High ne garantit pas
l'absence de vulnérabilités dans Juice Shop.

Les fonctionnalités Web3 et LLM nécessitant
des services supplémentaires ne sont pas
entièrement couvertes par ces tests.

## 13. Conclusion

Le scan DAST local et son automatisation dans
GitHub Actions sont opérationnels.

Les rapports permettent d'identifier et de
documenter les risques sans modifier les
vulnérabilités intentionnelles de Juice Shop.
