# 🐾 PattesZone.fr — Site d'affiliation Amazon Animaux

Site cloné depuis l'architecture JaiMaZone, niche **Animaux (chiens & chats)**.
Charte graphique : vert doux au lieu de orange.

---

## 📁 Structure

```
patteszone/
├── index.html                          ← page d'accueil (SEO inclus dès le départ)
├── a-propos.html
├── comment-nous-selectionnons.html
├── mentions-legales.html
├── confidentialite.html
├── programme-partenaires-amazon.html
├── sitemap.xml
├── robots.txt
├── .env.example                        ← à remplir avec tes clés
├── data/
│   └── produits.json                   ← squelette vide, à remplir via le scraper
├── css/
│   ├── variables.css                   ← palette VERTE (différente de JaiMaZone)
│   ├── styles.css                      ← identique à JaiMaZone (structure réutilisée)
│   └── utils.css
├── js/
│   ├── app.js                          ← version corrigée (affiche les images Amazon)
│   └── utils.js
├── assets/
│   └── favicon.svg                     ← logo patte stylisée
└── scraper/
    ├── scrape_amazon.py                ← scraper adapté niche animaux
    ├── generate_guide.py               ← génère les pages guides d'achat
    └── requirements.txt
```

---

## ⚠️ À FAIRE AVANT DE LANCER QUOI QUE CE SOIT

### 1. Remplir les clés API

Dans `.env.example`, remplace par tes vraies valeurs puis renomme en `.env`, OU utilise les commandes ci-dessous à chaque session terminal.

**Windows (PowerShell/CMD) :**
```bash
set MISTRAL_API_KEY=ta_cle_mistral
set AFFILIATE_TAG=ton_tag_amazon
```

**Linux/VPS (bash) :**
```bash
export MISTRAL_API_KEY="ta_cle_mistral"
export AFFILIATE_TAG="ton_tag_amazon"
echo 'export MISTRAL_API_KEY="ta_cle_mistral"' >> ~/.bashrc
echo 'export AFFILIATE_TAG="ton_tag_amazon"' >> ~/.bashrc
```

### 2. Vérifier les URLs de catégories Amazon

Le scraper utilise actuellement l'URL générale `amazon.fr/gp/bestsellers/pet-supplies` pour TOUTES les catégories (chiens, chats, toilettage, accessoires, santé) — confirmée fonctionnelle.

**Pour avoir des catégories vraiment séparées**, il faut trouver les URLs de sous-catégories exactes, comme on l'a fait pour JaiMaZone. Méthode :

1. Crée un fichier `find_urls.py` dans `scraper/` (copie celui de JaiMaZone, change juste l'URL de base en `https://www.amazon.fr/gp/bestsellers/pet-supplies`)
2. Lance-le, il liste tous les liens de sous-catégories trouvés
3. Repère les bonnes URLs pour : Chiens, Chats, Toilettage, Accessoires, Santé
4. Remplace les URLs dans `scrape_amazon.py` (dictionnaire `CATEGORIES` en haut du fichier)

---

## 🚀 ÉTAPES DE DÉPLOIEMENT (dans l'ordre)

### Étape 1 — Test en local

```bash
cd patteszone/scraper
pip install -r requirements.txt
set MISTRAL_API_KEY=ta_cle
set AFFILIATE_TAG=ton_tag

python scrape_amazon.py --cat chiens --max 5 --output ../data/produits.json
```

Vérifie `data/produits.json` — les produits doivent apparaître avec titre, prix, image.

### Étape 2 — Ouvrir en local avec Live Server

Ouvre `index.html` dans VS Code → clic droit → "Open with Live Server".
Vérifie que les produits s'affichent avec leurs images.

### Étape 3 — Scraper toutes les catégories

```bash
python scrape_amazon.py --max 10 --output ../data/produits.json
```

### Étape 4 — Générer les guides d'achat

```bash
python generate_guide.py --cat chiens
python generate_guide.py --cat chats
python generate_guide.py --cat toilettage
python generate_guide.py --cat accessoires
python generate_guide.py --cat sante
```

### Étape 5 — Créer le repo GitHub

```bash
cd patteszone
git init
git add .
git commit -m "Initial commit PattesZone"
```

Crée un nouveau repo vide sur GitHub (ex: `slyrj/patteszone`), puis :

```bash
git remote add origin https://github.com/TON_USER/patteszone.git
git branch -M main
git push -u origin main
```

### Étape 6 — Déployer sur le VPS (réutilise le même VPS que JaiMaZone)

Connecte-toi en SSH sur ton VPS Google Cloud, puis :

```bash
cd /var/www
sudo git clone https://github.com/TON_USER/patteszone.git
sudo chown -R $(whoami):$(whoami) /var/www/patteszone
```

### Étape 7 — Configurer Nginx pour ce 2ème site

```bash
sudo nano /etc/nginx/sites-available/patteszone
```

Colle :

```nginx
server {
    listen 80;
    server_name patteszone.fr www.patteszone.fr;
    root /var/www/patteszone;
    index index.html;
    location / {
        try_files $uri $uri/ =404;
    }
}
```

Active le site :

```bash
sudo ln -s /etc/nginx/sites-available/patteszone /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### Étape 8 — Pointer le domaine patteszone.fr

Chez OVH → Zone DNS de `patteszone.fr` → ajoute :
- Enregistrement A, vide, → IP de ton VPS (ex: 34.155.28.108)
- Enregistrement A, `www`, → même IP

Attends la propagation DNS (5-30 min), teste `http://patteszone.fr`.

### Étape 9 — Activer HTTPS

```bash
sudo certbot --nginx -d patteszone.fr -d www.patteszone.fr
```

### Étape 10 — Variables d'environnement sur le VPS

```bash
echo 'export MISTRAL_API_KEY="ta_cle"' >> ~/.bashrc
echo 'export AFFILIATE_TAG="ton_tag"' >> ~/.bashrc
source ~/.bashrc
```

### Étape 11 — Automatiser avec cron (mise à jour quotidienne)

```bash
crontab -e
```

Ajoute :

```
0 8 * * * cd /var/www/patteszone/scraper && python3 scrape_amazon.py --max 10 --output ../data/produits.json >> /var/log/patteszone_scraper.log 2>&1
```

(8h au lieu de 7h pour ne pas surcharger le VPS en même temps que JaiMaZone)

### Étape 12 — Google Search Console

1. Va sur https://search.google.com/search-console
2. Ajoute la propriété `patteszone.fr` (méthode "Domaine")
3. Ajoute l'enregistrement TXT donné par Google dans la Zone DNS OVH
4. Valide
5. Soumets le sitemap : `https://patteszone.fr/sitemap.xml`

---

## 🔧 DIFFÉRENCES AVEC JAIMAZONE

| Élément | JaiMaZone | PattesZone |
|---|---|---|
| Couleur accent | Orange `#ff9500` | Vert `#6fb88a` |
| Niche | Maison & Cuisine | Animaux |
| Catégories | robot-cuisine, cafe, entretien, cuisson, rangement | chiens, chats, toilettage, accessoires, sante |
| URL Amazon | `/bestsellers/kitchen` | `/bestsellers/pet-supplies` |

Le reste (structure HTML, logique JS, scraper, guides) est **strictement identique** — seule la config change.

---

## 📋 CHECKLIST RAPIDE

- [ ] Clés API renseignées (Mistral + Tag Amazon)
- [ ] URLs sous-catégories Amazon vérifiées (optionnel mais recommandé)
- [ ] Scraper testé en local
- [ ] 50 produits visibles sur Live Server
- [ ] Repo GitHub créé et poussé
- [ ] Site cloné sur le VPS
- [ ] Nginx configuré
- [ ] DNS patteszone.fr pointé
- [ ] HTTPS activé (Certbot)
- [ ] Cron job configuré
- [ ] Guides générés (5)
- [ ] Google Search Console validé + sitemap soumis
