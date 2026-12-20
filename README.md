<p align="center">
  <img src="./assets/lorenzo.svg" width="100%" alt="Ciao, sono Lorenzo, @AZenitXL. La palla 8 si allena col bilanciere.">
</p>

<p align="center">
  Studio <b>Fisica a Padova</b>, scrivo codice in <b>Python e C++</b>, corro e sollevo pesi.<br>
  A lezione trascuro l’attrito. Poi esco a correre sul bagnato e cambio modello.
</p>

## 🕹️ Scegli un esperimento

<p align="center">
  <a href="https://github.com/AZenitXL/Billiard"><img src="./assets/biliardo.svg" width="32%" alt="Biliardo in Python"></a>
  <a href="https://github.com/AZenitXL/Legomindstorm-EV3-Python-car"><img src="./assets/ev3.svg" width="32%" alt="Auto LEGO EV3 in Python"></a>
  <a href="https://github.com/AZenitXL/spring_constant"><img src="./assets/molla.svg" width="32%" alt="Costante elastica in C++"></a>
</p>

- **Biliardo** · La mia risposta breve alla domanda «in che buca va?» dura [20 slide](https://github.com/AZenitXL/Billiard/blob/main/docs/Berlino.pdf).
- **Auto LEGO** · Tre motori, un controller PS4 e la modalità Sport. Il clacson era scientificamente indispensabile.
- **Molla** · In palestra faccio serie da dieci. In laboratorio pure, ma poi mi chiedono anche il test del χ².

## 🎱 In che buca va?

Parti da **A**. Mira **3** quadretti a destra e **2** in alto. Il tavolo misura **10 × 4** e le sponde riflettono come specchi. Scegli la prima buca che raggiungi, senza sbirciare il codice.

<p align="center">
  <img src="./assets/tiro.svg" width="540" alt="Tavolo di 10 per 4 quadretti. A è in basso a sinistra, B in basso a destra, C in alto a destra e D in alto a sinistra. Il tiro parte da A con pendenza 2/3.">
</p>

<details>
<summary><b>B</b> · In basso a destra</summary>

Colonna giusta, piano sbagliato. La pallina è salita e scesa per cinque altezze del tavolo. Prova a contarle sulle dita.

</details>

<details>
<summary><b>C</b> · In alto a destra</summary>

**Imbucata!** Hai fatto quattro rimbalzi sulle sponde lunghe e due su quelle corte. Ora puoi dire «l’avevo calcolato» anche se hai tirato a caso.

<p align="center">
  <img src="./assets/replay.svg" width="540" alt="La traiettoria completa da A a C dopo sei rimbalzi.">
</p>

Il trucco è [riflettere il tavolo](https://github.com/AZenitXL/Billiard/blob/main/billiard/geometry.py) a ogni rimbalzo. La pallina va dritta finché non incontra un angolo, dopo 30 quadretti verso destra e 20 verso l’alto. Tre larghezze e cinque altezze, entrambe dispari. Si finisce in **C**.

</details>

<details>
<summary><b>D</b> · In alto a sinistra</summary>

Hai preso la sponda giusta. Al primo ritorno sul lato sinistro, però, la pallina è ancora a **4/3 di quadretto** dalla buca. Il professore non accetta «circa zero».

</details>

---

<details>
<summary>🏋️ <b>Apri la mia scheda di allenamento</b></summary>

| Giorno | Esercizio | Serie |
| --- | --- | --- |
| Lunedì | <code>git push</code> | 3 × 8 |
| Mercoledì | <code>git pull</code> | 3 × 10 |
| Venerdì | <code>git legs</code> | <code>git: 'legs' is not a git command.</code> |

Da quando Git si rifiuta di allenarmi le gambe, vado a correre.

</details>
