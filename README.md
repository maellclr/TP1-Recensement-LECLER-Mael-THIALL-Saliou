# 📊 TP1 — Analyse de l'évolution de la population (SAÉ 105)

Ce projet a pour objectif d'analyser l'évolution démographique d'**Auxerre**, de son **agglomération** (immédiate et totale), des **10 communes les plus peuplées de l'Yonne**, du **département de l'Yonne** et de la région **Bourgogne** entre **2008 et 2023**.

---

## 📁 Fichiers nécessaires

Le script "TP1_Recensement.py" doit se trouver dans le même dossier que les 4 fichiers de données INSEE suivants :
- "donnees_2008.csv" (séparateur  ' , ' )
- "donnees_2016.csv" (séparateur  ' , ' )
- "donnees_2021.csv" (séparateur  ' ; ' )
- "donnees_2023.csv" (séparateur  ' ; ' )

---

## 🚀 Prérequis et exécution

Le script utilise uniquement le module standard **csv** et la bibliothèque **matplotlib** (pour les graphiques).

1. Installer matplotlib :
   
   pip install matplotlib
   
2. Lancer le script :
   
   "python TP1_Recensement.py"
   

---

## ⚙️ Ce que fait le script

1. **Lecture et harmonisation des données** : lit les 4 fichiers CSV en s'adaptant à leurs différences (séparateurs , vs ;, colonnes différentes, codes communes sur 3 ou 5 chiffres).
2. **Calcul des totaux** : regroupe les populations pour Auxerre, l'agglomération immédiate (5 communes), l'agglomération totale (29 communes), l'Yonne et la Bourgogne.
3. **Classement** : identifie les 10 communes les plus peuplées de l'Yonne selon les années.
4. **Affichage console** : affiche un résumé chiffré, les variations en nombre d'habitants et en pourcentage (2008 -> 2023), ainsi que le détail par année.
5. **Visualisation** : génère une fenêtre contenant 4 graphiques comparatifs.

---

## 🔍 Explication des commandes techniques 

### 1. Lecture des fichiers et nettoyage des données
- **csv.DictReader(f, delimiter=';')**  
  Lit le fichier CSV ligne par ligne en transformant chaque ligne en **dictionnaire**. Cela permet d'accéder aux valeurs par le nom de la colonne (ex. ligne['PTOT']) plutôt que par un numéro d'index. L'argument delimiter précise le caractère qui sépare les colonnes (; ou ,).
- **.zfill(5) / .zfill(2) / .zfill(3)**  
  Signifie *zero fill* (remplir avec des zéros à gauche). Si un code département vaut '8' ou un code commune '24', .zfill(2) et .zfill(3) les transforment en '08' et '024'. Cela garantit que tous les codes INSEE ont bien **5 chiffres**.
- **code_com[:2]**  
  Découpage de chaîne de caractères (*slicing*) : récupère les **2 premiers caractères** du code INSEE, ce qui correspond au numéro du département (ex. '89024'[:2] donne '89').
- **.strip()**  
  Supprime les espaces inutiles au début et à la fin d'un nom de commune.

### 2. Dictionnaires, compréhensions et tri
- **pop_yonne = {a: {} for a in annees}**  
  *Compréhension de dictionnaire* : crée en une seule ligne un dictionnaire dont les clés sont les années (2008, 2016, 2021, 2023) et dont chaque valeur est un dictionnaire vide destiné à contenir {code_commune: population}.
- **pop_yonne[a].get(c, 0)**  
  Cherche la population de la commune c pour l'année a. Si la commune n'existait pas encore cette année-là (ex. avant une fusion), .get() renvoie 0 au lieu de faire planter le programme avec une erreur KeyError.
- **sorted(pop_yonne[2023].items(), key=lambda x: x[1], reverse=True)[:10]**  
  - .items() transforme le dictionnaire en une liste de paires (code, population).
  - key=lambda x: x[1] est une petite fonction anonyme qui dit à Python de **trier selon la deuxième valeur** de chaque paire (x[1], c'est-à-dire la population) et non selon le code INSEE (x[0]).
  - reverse=True trie du plus grand au plus petit (ordre décroissant).
  - [:10] ne garde que les **10 premiers** résultats.

### 3. Formatage des textes dans les print()
- **f"{val:,}".replace(",", " ")**  
  Formate les grands nombres avec une virgule comme séparateur de milliers (ex. `353,611`), puis remplace la virgule par un espace pour respecter la notation française (353 611).
- **:+d et :+.2f**  
  - :+d affiche un nombre entier en forçant le signe **+** ou **-** devant (ex. -3546 ou +356).
  - :+.2f fait la même chose pour un nombre à virgule, en l'arrondissant à **2 décimales** (ex. -8.99).
- **:25s**  
  Réserve une largeur minimale de **25 caractères** pour une chaîne de texte (*string*). Si le nom de la ville est plus court, Python ajoute des espaces à droite pour que tous les deux-points (:) soient alignés verticalement dans le terminal.

### 4. Commandes de graphiques (matplotlib)
- **fig, ((ax1, ax2), (ax3, ax4)) = plt.subplots(2, 2, figsize=(16, 10))**  
  Crée une grande figure (fig) découpée en une grille de **2 lignes sur 2 colonnes**, soit 4 sous-graphiques (ax1, ax2, ax3, ax4). figsize=(16, 10) règle la taille totale de la fenêtre en pouces (largeur × hauteur).
- **ax1.plot(annees, evol_auxerre, marker='o', label='Auxerre')**  
  Trace une courbe avec les années en abscisse ($x$) et la population en ordonnée ($y$).  
  - marker définit la forme des points ('o' rond, 's' carré, '^' triangle, 'D' losange, '.' point fin).  
  - label donne le nom de la courbe qui apparaîtra dans la légende.
- **ax1.set_title(...) / set_xlabel(...) / set_ylabel(...)**  
  Définissent respectivement le titre du graphique, le nom de l'axe horizontal et le nom de l'axe vertical.
- **ax1.set_xticks(annees)**  
  Force l'axe horizontal à n'afficher que les graduations exactes correspondant aux années étudiées (2008, 2016, 2021, 2023), sans années intermédiaires inutiles.
- **ax1.legend(fontsize=8, loc='center right')**  
  Affiche la légende des courbes. fontsize règle la taille du texte et loc indique sa position sur le graphique.
- **ax1.grid(True, linestyle='--', alpha=0.6)**  
  Ajoute une grille en arrière-plan pour faciliter la lecture : en pointillés ('--') et semi-transparente (alpha=0.6).
- **ax3.text(x, y, texte, ha='center', fontsize=9, fontweight='bold')**  
  Écrit la valeur exacte de la population juste au-dessus de chaque point du graphique. On ajoute un léger décalage vertical (+ 300 ou + 800) pour que le texte ne touche pas la courbe, et ha='center' centre le texte horizontalement par rapport au point.
- **plt.tight_layout()**  
  Ajuste automatiquement les marges et les espacements entre les 4 graphiques afin que les titres, axes et légendes ne se chevauchent pas.
- **plt.savefig('evolution_population_complete.png', dpi=150)** *(commentée par défaut)*  
  Enregistre le résultat sous forme d'image PNG. dpi=150 contrôle la netteté (résolution en points par pouce). Il suffit de retirer le # devant cette ligne pour activer la sauvegarde.
- **plt.show()**  
  Ouvre la fenêtre interactive et affiche les graphiques à l'écran.
