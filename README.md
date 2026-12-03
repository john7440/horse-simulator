# Horse Race Simulator

Simulation de course hippique en Python, jouable tour par tour dans le terminal. Chaque cheval progresse sur une piste de 2 400 mètres selon un lancer de dé et une table de vitesse.

## Lancer la simulation

Avec Python 3, depuis la racine du dépôt :

```bash
python -m pip install colorama
python horse_simulator.py
```

Le terminal affiche les instructions en anglais.

## Déroulement

1. Choisir entre 12 et 20 chevaux.
2. Demander un classement de 3, 4 ou 5 places.
3. Appuyer sur Entrée pour avancer d’un tour. Saisir `Q` à l’invite d’un tour pour arrêter la simulation ; le classement est alors affiché à partir de l’état courant.

Le terminal affiche une barre de progression, les disqualifications éventuelles et le classement. Les chevaux qui n’ont pas franchi l’arrivée apparaissent sans temps d’arrivée. [horse_simulator.py](horse_simulator.py) contient l’ensemble de la simulation.
