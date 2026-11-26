# Mini-projet : Apprentissage automatique

Le projet porte sur le décrochage et la réussite des étudiants à partir de la base UCI *Predict Students' Dropout and Academic Success*.

## Organisation du travail

1. Arbre de décision programmé avec NumPy et Pandas pour sélectionner huit caractéristiques.
2. Comparaison de la régression logistique et du SVM avec le F1-score macro, les matrices de confusion et les courbes ROC.
3. Regroupement avec K-means, choix du nombre de groupes par le score de silhouette et étude de leur composition.

## Contenu du dossier

- `Projet_Decrochage_Etudiants.ipynb` : code et explications des trois parties.
- `generer_rapport.py` : création du rapport Word à partir des résultats du notebook.
- `Rapport_Mini_Projet.docx` : rapport de 10 pages, à actualiser en exécutant le notebook.
- `requirements.txt` : bibliothèques nécessaires.
- `figures/` : graphiques et résultats enregistrés pendant l'exécution.

## Exécution

Si le fichier `data.csv` est déjà disponible, le placer dans le même dossier que le notebook. Sinon, le notebook tente de le télécharger depuis UCI.

Dans PowerShell, ouvrir le dossier et exécuter :

```powershell
python -m pip install -r requirements.txt
python -m notebook
```

Ouvrir `Projet_Decrochage_Etudiants.ipynb`, puis choisir **Kernel > Restart Kernel and Run All Cells**. La dernière cellule génère le rapport Word avec les scores et les graphiques calculés. Fermer le document Word avant l'exécution pour éviter un fichier verrouillé. Enregistrer le notebook après exécution.

Vérifier ensuite le rapport, les noms sur la page de garde et le nombre de pages, puis exporter le Word en PDF si nécessaire.

Source : https://archive.ics.uci.edu/dataset/697 — DOI : 10.24432/C5MC89 (CC BY 4.0).
