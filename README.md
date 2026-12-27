# זמני תפילות דולב – webapp

Deux versions, un seul site :

| Page | Pour qui | Ce qu'on peut faire |
|---|---|---|
| `index.html` | tous les fidèles | consulter seulement : prochaine prière, horaires du jour, Chabbat, tableau du mois, **הודעות** (דבר הרב + הודעות הגבאים). Installable, hors-ligne, partage WhatsApp. |
| `gabbai.html` | gabbaïm, Rav, admin (connexion obligatoire) | publier des annonces, modifier le tableau case par case, mettre à jour depuis une photo/PDF, gérer l'équipe (admin). |

Les données sont dans Supabase (projet Tzofe, tables `dolev_*`) : tout le monde peut lire, seuls les comptes déclarés gabbaïm peuvent écrire. `data.json` sert de base de secours (Tevet + Shevat 5787) ; ce qui est enregistré par les gabbaïm le remplace automatiquement.

## Mise en ligne (GitHub Pages)
1. Créer un dépôt public `dolev-tfilot`, y déposer tous les fichiers.
2. Settings → Pages → *Deploy from a branch*, `main`, `/ (root)`.
3. Lien public : `https://itzhakg613.github.io/dolev-tfilot/`
   Lien gabbaïm : `https://itzhakg613.github.io/dolev-tfilot/gabbai.html`

## À faire une fois dans Supabase (projet Tzofe)
1. **Lecture des photos/PDF (gratuit, Google Gemini)** : créer une clé sur https://aistudio.google.com/apikey, puis Edge Functions → Secrets → ajouter `GEMINI_API_KEY`. Sans ça, tout marche sauf « עדכון מתמונה ». Modèles essayés dans l'ordre : `gemini-3.5-flash`, `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite` (secret optionnel `GEMINI_MODEL` pour en imposer un).
2. **Liens des e-mails** (confirmation d'inscription, mot de passe oublié) : Authentication → URL Configuration → Redirect URLs → ajouter `https://itzhakg613.github.io/dolev-tfilot/gabbai.html`.

## Ajouter un gabbaï
1. Il ouvre `gabbai.html` → « הרשמה בפעם הראשונה » avec son e-mail et un mot de passe, puis confirme l'e-mail reçu.
2. Toi (admin) : onglet **גבאים** → son e-mail, son nom, le rôle (גבאי / רב / מנהל).
Ton compte `itzhak.gravrel@gmail.com` est déjà admin.
