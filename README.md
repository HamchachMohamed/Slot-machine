# 🎰 Machine à Sous Python

Jeu Python simulant une machine à sous : le joueur dépose une somme, choisit lignes et mise, la machine tire une grille 3x3 de symboles aléatoires, calcule les gains si des lignes complètes correspondent, et répète tant que le joueur a du solde.

## 🎮 Comment jouer

1. **Déposez de l'argent** - Entrez le montant initial que vous souhaitez jouer
2. **Choisissez vos lignes** - Sélectionnez sur combien de lignes parier (1-3)
3. **Placez votre mise** - Définissez le montant par ligne (1$-100$)
4. **Regardez les résultats** - La machine génère une grille 3x3 de symboles
5. **Collectez vos gains** - Les lignes complètes identiques rapportent des gains
6. **Continuez ou arrêtez** - Jouez tant que vous avez du solde

## 🎯 Règles du jeu

### Symboles et valeurs
- **A** : 5x votre mise (le plus rare - 2 symboles dans le pool)
- **B** : 4x votre mise (4 symboles dans le pool)
- **C** : 3x votre mise (6 symboles dans le pool)
- **D** : 2x votre mise (le plus commun - 8 symboles dans le pool)

### Lignes gagnantes
Une ligne est gagnante si les **3 symboles sont identiques** horizontalement :
```
A | A | A  ← Ligne gagnante (5x la mise)
B | C | D  
D | D | B  
```

### Limites
- **Mise minimum** : 1$ par ligne
- **Mise maximum** : 100$ par ligne
- **Lignes maximum** : 3 lignes simultanément

## 🚀 Installation et lancement

### Prérequis
- Python 3.6 ou plus récent

### Lancer le jeu
```bash
python main.py
```

## 📝 Exemple de partie

```
What would you like to deposit? $50
Current balance is 50$
Press enter to play (q to quit):
Enter the number of lines to bet on (1-3)? 2
What would you like to bet on each line? $5
You are betting 5 on 2 lines. Total bet is equal to: 10 $

D | D | D
A | B | C
B | C | A

You won 10$!
You won on lines: 1
Current balance is 50$
```

## 🔧 Structure du code

- `check_winnings()` - Vérifie les lignes gagnantes et calcule les gains
- `get_slot_machine_spin()` - Génère la grille aléatoire de symboles
- `print_slot_machine()` - Affiche la grille de résultats
- `deposit()` - Gère le dépôt initial
- `get_number_of_lines()` - Demande le nombre de lignes
- `get_bet()` - Demande la mise par ligne
- `spin()` - Gère une partie complète
- `main()` - Boucle principale du jeu

## 🎲 Probabilités

Avec le pool de symboles défini, les probabilités approximatives sont :
- **A** : ~10% de chance par position
- **B** : ~20% de chance par position  
- **C** : ~30% de chance par position
- **D** : ~40% de chance par position

## 📄 Licence

Ce projet est libre d'utilisation à des fins éducatives.
