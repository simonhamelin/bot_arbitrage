# bot_arbitrage

Projet personnel de mai-juin 2025 : des bots de trading crypto en Python, surtout une stratégie « straddle » sur BTC/USDT testée en backtest. Les dossiers `test1` à `test4` sont des essais successifs ; `straddle_trading_bot/` est la dernière version.

## Contenu

| Dossier | Contenu |
|:--|:--|
| `straddle_trading_bot/` | Backtest d'un straddle (call + put à la monnaie, 30 jours) sur les bougies 1 h BTC/USDT de Binance, 2023-2024, avec rapport texte et graphiques |
| `test4/` | Version précédente de la stratégie straddle (indicateurs TA-Lib, prime Black-Scholes) |
| `test3/` | Brouillon : 24 fichiers sur 31 sont vides, les 7 autres sont identiques à ceux de `test4/tests/` |
| `test2/` | Premier essai : positions long et short ouvertes ensemble quand la volatilité dépasse son 75e percentile, objectifs et stops tirés de la volatilité, boucle continue en mode `dry_run` par défaut |
| `test1/` | Copie non modifiée de la version démo de [Barbotine](https://github.com/rexonelo/barbotine-arbitrage-bot) (arbitrage inter-exchanges avec ccxt), sous licence [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) |

## Points techniques

- Les prix du sous-jacent sont réels (bougies téléchargées par lots de 1 000 via ccxt), les options sont simulées : prime du straddle calculée par Black-Scholes avec la volatilité réalisée annualisée sur 20 barres, bornée entre 10 % et 300 %.
- Signal d'entrée à 7 critères agrégés en score (percentile de volatilité, consolidation du prix, RSI entre 35 et 65, volume, volatilité en hausse, écart SMA 20 / SMA 50, position dans le range) ; entrée si le score atteint 0,75.
- Gestion du risque : nombre de contrats = budget de risque (1,2 % du capital) / prime, divisé par deux après 2 pertes consécutives ; sorties par take-profit, stop-loss resserré quand la valeur temps fond, timeout de 36 h et effondrement de la volatilité ; backtest arrêté après 3 pertes consécutives ou 5 % de perte sur le capital initial.
- Code découpé en modules (`config`, `data_manager`, `straddle_strategy`, `visualization`), positions en `dataclass`, configuration validée au lancement.

## Limites connues

- Avec la configuration versionnée, le backtest ne prend aucun trade (voir les rapports de `straddle_trading_bot/output/`) et `main.py` se termine sur `KeyError: 'total_trades'`.
- Les couvertures long/short sont décidées et journalisées, mais leur P&L n'est pas compté.
- Les profils `CONSERVATIVE`, `BALANCED` et `AGGRESSIVE` de `config.py` sont déclarés mais pas appliqués.
- `tests/test_straddle_bot.py` et `tests/quick_test.py` échouent à l'import en l'état.

## Stack

Python 3, ccxt, pandas, NumPy, Matplotlib, seaborn ; TA-Lib dans `test2/` et `test4/`, scikit-learn dans `test2/`.

## Arborescence

```
straddle_trading_bot/
├── main.py            # lancement : données, backtest, graphiques, rapport
├── src/
│   ├── config.py      # paramètres de la stratégie et du risque
│   ├── data_manager.py
│   ├── straddle_strategy.py
│   └── visualization.py
├── tests/
├── tools/             # analyse des données, recherche de paramètres
└── output/            # rapports des runs
test1/ test2/ test3/ test4/
```

## Lancement

Le script télécharge les données publiques de Binance : aucune clé API n'est nécessaire.

```bash
cd straddle_trading_bot
pip install -r requirements.txt
python main.py
```
