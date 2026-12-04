# 📊 Personal Dashboard — Performance & Reselling

Application web locale développée avec **FastAPI**, **Tailwind CSS** et **Chart.js**, conçue pour centraliser le suivi de mes performances sportives (via Garmin Connect) ainsi que la gestion de mon activité d'achat/revente.

---

## ✨ Fonctionnalités

### 🏃 Suivi Sportif & Records (Garmin Connect)
* **Statistiques annuelles & graphiques :** Visualisation dynamique des kilomètres parcourus et du volume horaire mois par mois (filtré exclusivement sur la course à pied).
* **Calcul automatique des Records Personnels (PR) :** Extraction automatique des meilleurs chronos historiques sur **5 km**, **10 km**, **Semi-Marathon** et **Marathon**.
* **Journal multi-sports :** Historique détaillé de toutes les activités enregistrées (course à pied, vélo, natation, marche, etc.) avec calcul d'allure et dénivelé.

### 👕 Gestion Achat / Revente (Whatnot $\rightarrow$ Vinted)
* **Suivi des stocks en temps réel :** Classement des articles par statut (*En transit*, *Chez moi*, *Vendu*).
* **Calcul automatique des marges :** Suivi du capital investi, du chiffre d'affaires encaissé, du stock dormant et du bénéfice net dégagé.
* **Persistance locale :** Sauvegarde légère au format JSON (exclu du dépôt public pour la confidentialité).

---

## 🛠️ Stack Technique

* **Backend :** Python 3, FastAPI, Uvicorn, Jinja2
* **API & Data :** `garminconnect`, `python-dotenv`
* **Frontend :** HTML5, Tailwind CSS (Dark Mode), Chart.js

---

