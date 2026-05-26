# aidlink-legal

Documents juridiques publics de l'application iOS **AidLink**, hébergés via GitHub Pages.

## URLs publiques

- Accueil : <https://cedriksaraiva.github.io/aidlink-legal/>
- Politique de confidentialité : <https://cedriksaraiva.github.io/aidlink-legal/confidentialite.html>
- Mentions légales : <https://cedriksaraiva.github.io/aidlink-legal/mentions-legales.html>

L'URL `confidentialite.html` est celle déclarée à App Store Connect (champ « URL d'engagement de confidentialité ») et à la review Apple (Guideline 5.1.1).

## Sources canoniques

Les **sources Markdown** de référence sont maintenues dans le dépôt principal de l'application, sous `docs/legal/` :

- <https://github.com/cedriksaraiva/AidLink/blob/main/docs/legal/PRIVACY_POLICY.md>
- <https://github.com/cedriksaraiva/AidLink/blob/main/docs/legal/MENTIONS_LEGALES.md>

Ce dépôt-ci ne contient que le **rendu HTML statique** de ces sources. Toute modification de fond doit être faite dans le dépôt principal, puis répercutée ici.

## Mise à jour du contenu

1. Éditer le `.md` dans le dépôt `AidLink` (`docs/legal/`).
2. Régénérer le `.html` correspondant ici (édition manuelle ou conversion).
3. Bumper la « Version » et la date « En vigueur depuis » en tête du document.
4. Mettre à jour `Constants.currentTermsVersion` dans l'app si modification substantielle.
5. Commit + push — GitHub Pages se redéploie automatiquement (1–2 min).

## Hébergement

GitHub Pages — branche `main`, racine `/`.

## Contact

<cedriksaraiva@icloud.com>

---

© 2026 Cédrik Saraiva
