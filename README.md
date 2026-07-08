# Calmy — pages légales

Pages statiques (Politique de confidentialité + Conditions d'utilisation) pour
l'App Store / Play Store, hébergées gratuitement via **GitHub Pages**.

## Avant de publier
Remplace dans les fichiers HTML : `[Calmy]` (nom), la date, `[ton-email@exemple.com]`
(email de contact) et les prix si besoin.

## Publier sur GitHub Pages

```bash
# 1. Se connecter à GitHub (interactif, une seule fois)
gh auth login

# 2. Créer le dépôt public + pousser (depuis ce dossier)
gh repo create calmy-legal --public --source=. --remote=origin --push

# 3. Activer GitHub Pages sur la branche main (racine)
gh api -X POST repos/{owner}/calmy-legal/pages -f "source[branch]=main" -f "source[path]=/"
```

Tes URLs seront alors :
- `https://<ton-user>.github.io/calmy-legal/privacy.html`
- `https://<ton-user>.github.io/calmy-legal/terms.html`

## Ensuite
- Mets ces URLs dans **App Store Connect** (Privacy Policy URL, Support URL) et
  dans l'app (`TERMS_URL` / `PRIVACY_URL` de `SubscriptionScreen.tsx`).
