# Revue de sécurité

Date : 2026-12-20

## Résumé

Un problème de gravité moyenne a été confirmé dans le projet `formulaires`. Aucun défaut exploitable n'a été confirmé dans les cinq autres projets lors de cette revue.

| Gravité | Fichier | Constat | Confiance |
|---|---|---|---|
| Moyenne | `components/form/formulaire.vue:146` | Le gestionnaire de soumission écrit l'objet complet du formulaire dans la console du navigateur, y compris le mot de passe et sa confirmation. | 9/10 |
| Moyenne | `components/form/formulaire2.vue:110` | Le second formulaire écrit des données personnelles (nom, courriel, adresse et téléphone) dans la console du navigateur. | 9/10 |

Ces journaux sont accessibles dans la console du navigateur et peuvent être conservés ou collectés par des outils locaux de diagnostic. Les mots de passe et les coordonnées personnelles ne doivent pas être journalisés. Supprimer ces appels de journalisation; pour un usage réel, transmettre les données à un service sécurisé et validé, et éviter de conserver les mots de passe plus longtemps que nécessaire.

## État par projet

| Projet | Résultat |
|---|---|
| `bonne-annee` | Aucune vulnérabilité confirmée ni secret intégré détecté. |
| `calculatrice` | Aucune vulnérabilité confirmée. L'évaluateur utilise `Function()` et une validation par expressions régulières, actuellement restreinte par l'interface. Remplacer cette approche par un parseur arithmétique réduirait le risque de régression. |
| `convertisseur` | Aucune vulnérabilité confirmée. Les taux de change sont simulés localement; aucun appel à une API externe n'a été relevé. |
| `formulaires` | Les journaux du navigateur exposent des mots de passe et des données personnelles, comme détaillé ci-dessus. |
| `morpion` | Aucune vulnérabilité confirmée ni secret intégré détecté. |
| `quiz-mania` | Aucune vulnérabilité confirmée ni secret intégré détecté. |

## Limites et recommandations

- Les six projets déclarent `nuxt@3.21.6`, `tailwindcss@4.3.0` et `@tailwindcss/vite@4.3.0`.
- Aucun fichier de verrouillage n'est présent. Les versions transitives et leur état CVE n'ont donc pas pu être confirmés. Ajouter et versionner un lockfile par projet pour des installations reproductibles.
- Les applications chargent Font Awesome 6.5.0 depuis cdnjs; envisager l'auto-hébergement ou une vérification d'intégrité SRI.
- Une recherche ciblée de formats courants de secrets n'a rien détecté; elle ne remplace pas un audit exhaustif.
- Le build local n'a pas pu être vérifié, car Nuxt n'était pas installé dans l'environnement au moment du test.
