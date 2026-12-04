# DEV-10 - Analyse SAST avec CodeQL

## 1. Objectif

Détecter automatiquement les vulnérabilités dans
le code source de OWASP Juice Shop à l'aide de
l'analyse statique SAST.

## 2. Outil utilisé

- GitHub CodeQL
- CodeQL Action v4
- Langages : JavaScript et TypeScript
- Suite de requêtes : security-extended

## 3. Configuration

Workflow :
.github/workflows/codeql-analysis.yml

Le workflow utilise les étapes suivantes :

1. Checkout du code source.
2. Initialisation de CodeQL.
3. Autobuild.
4. Analyse du code.
5. Transmission des résultats à GitHub Code Scanning.

## 4. Résultats

Date : 04/12/2026

Nombre de fichiers analysés : 674.

| Sévérité | Nombre |
|---|---:|
| Critical | 7 |
| High | 35 |
| Medium | 14 |
| Total | 56 |

## 5. Exemples de vulnérabilités

- Server-Side Request Forgery (SSRF).
- Code Injection.
- Template Object Injection.
- Type Confusion.
- Requêtes utilisant des données non fiables.
- Utilisation d'algorithmes de hachage faibles.

## 6. Problèmes rencontrés et solutions

Mise à jour des actions CodeQL vers la version 4.

Ajout du déclenchement workflow_dispatch.

Validation du déclenchement automatique après
un push sur la branche de sécurité.

## 7. Preuve de validation

Commit : a6dac3cb1

Exécution GitHub Actions :
https://github.com/salmakhallouki/juice-shop-app/actions/runs/47205092193

Statut : Success.

## 8. Conclusion

L'analyse SAST est opérationnelle et intégrée
dans GitHub Actions.

Les alertes sont consultables dans GitHub
Security and quality, section Code scanning.

Les vulnérabilités intentionnelles de Juice Shop
sont conservées.
