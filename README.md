# DataEraser
**Outil local de nettoyage de présence numérique**

> Aucune donnée envoyée à des tiers. Tout tourne en local sur votre machine.

---
### IMPORTANT : SUIVRE LES ETAPES DE LA DOCUMENTATION CI DESSOUS

## Etapes d'installation 


> Télécharger le dossier ZIP (ou bien git clone pour les connaisseurs)
<img width="398" height="323" alt="zip" src="https://github.com/user-attachments/assets/e1c7a7a7-3da4-4739-b7e5-2848a15d1964" />

> Extraire le dossier : clic droit → "Extraire" ou "Extraire tout"
<img width="510" height="511" alt="extract" src="https://github.com/user-attachments/assets/ef035175-b762-4cf9-bfb8-bde12ed148d3" />


> Suivre les étapes ci dessous en fonction de votre système d'exploitation

## Lancement (choisissez selon votre système)

### Mac
Dossier `release-mac` → double-clic `DataEraser`

### Windows
Dossier `release-windows` → double-clic `DataEraser`

### Linux - dans le terminal :
```bash
chmod +x DataEraser.sh
bash DataEraser.sh
```

> Le navigateur s'ouvre automatiquement sur http://localhost:5000
> Ctrl+C dans le terminal pour arrêter l'outil.

---

## Fonctionnalités

| Étape | Fonction | Mode |
|-------|----------|------|
| 01 Identité | Nom, prénom, variantes + choix des modes de recherche | Local |
| 02 Recherche | 14 moteurs × N variantes + 4 Registres publics FR | Liens |
| 03 Fuites | Have I Been Pwned par email | Lien |
| 04 Emails RGPD | Génération Art.17 pour chaque site identifié | **100% local** |
| 05 Déréférencement | Formulaires Google, Bing, CNIL… + email générique | Liens |

---

## Modes de recherche
- **"Prénom Nom"** - avec guillemets (recherche exacte)
- **"Nom Prénom"** - avec guillemets (ordre inversé)
- **Prénom Nom** - sans guillemets (résultats plus larges)

Chaque moteur génère un lien par mode coché, déroulables en accordéon.

---

## RGPD - Base légale
- **Article 17** - Droit à l'effacement
- **Article 21** - Droit d'opposition
- Délai de réponse légal : **30 jours**
- Recours : **CNIL** (cnil.fr/fr/plaintes)
