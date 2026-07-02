# VAEP-lite: Valuing Player Actions at FIFA World Cup 2022

End-to-end implementation of the VAEP framework by Decroos, Bransen, Van Haaren & Davis (KDD 2019), applied to StatsBomb open data from WC 2022.

Built using the official socceraction library by the DTAI Sports Analytics Lab, KU Leuven.

## Top 20 players by VAEP/90
![Top 20 players](outputs/top_players_vaep.png)

## ROC curves
![ROC curves](outputs/roc_curves.png)

## Results
- Bukayo Saka #1 — 0.817 VAEP/90
- Julian Alvarez #2 — 0.675 VAEP/90
- Mbappe #4 — large defensive penalty (-0.259 def/90)
- Messi #163 — offensive value cancelled by defensive penalty

## Run it
pip install -r requirements.txt
jupyter notebook

Run notebooks 01 -> 02 -> 03 in order.

## Reference
Decroos, T., Bransen, L., Van Haaren, J., & Davis, J. (2019). Actions Speak Louder than Goals. KDD 2019.
