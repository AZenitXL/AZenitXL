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
<p align="center">
  <a href="https://github.com/AZenitXL/metodi-computazionali-gas-serra"><img src="./assets/gas-serra.svg" width="32%" alt="Gas serra in Python. Apri il notebook su CO₂, atmosfera e oceano."></a>
  <a href="https://github.com/AZenitXL/metodi-computazionali-gas-serra"><img src="./assets/fibre-muscolari.svg" width="32%" alt="Fibre muscolari in Python. Apri il notebook sul modello di Morris–Lecar."></a>
</p>

- **[Biliardo](https://github.com/AZenitXL/Billiard)** · La mia risposta breve alla domanda «in che buca va?» dura [20 slide](https://github.com/AZenitXL/Billiard/blob/main/docs/Berlino.pdf).
- **[Auto LEGO](https://github.com/AZenitXL/Legomindstorm-EV3-Python-car)** · Tre motori, un controller PS4 e la modalità Sport. Il clacson era scientificamente indispensabile.
- **[Molla](https://github.com/AZenitXL/spring_constant)** · In palestra faccio serie da dieci. In laboratorio pure, ma poi mi chiedono anche il test del χ².
- **[Gas serra](https://github.com/AZenitXL/metodi-computazionali-gas-serra)** · [Notebook](https://github.com/AZenitXL/metodi-computazionali-gas-serra/blob/main/notebooks/01_problema1_co2.ipynb) · Le emissioni iniziano a calare. La CO₂ in atmosfera ha ricevuto il messaggio?
- **[Fibre muscolari](https://github.com/AZenitXL/metodi-computazionali-gas-serra)** · [Notebook](https://github.com/AZenitXL/metodi-computazionali-gas-serra/blob/main/notebooks/02_problema2_fibre.ipynb) · Oggi alleno le gambe in Python. Aumento il potenziale iniziale di 0,1 mV e guardo cosa succede.

<details>
<summary>🌍 <b>Se le emissioni raggiungono il picco nel 2100, quando lo raggiunge la CO₂ in atmosfera?</b></summary>

**Circa 214 anni dopo**, nella mia simulazione. La CO₂ continua ad accumularsi finché le emissioni superano quanto l’oceano assorbe. Il massimo arriva intorno al 2314, quando i due flussi si bilanciano.

Le date dipendono dallo scenario simulato. [Guarda le curve](https://github.com/AZenitXL/metodi-computazionali-gas-serra/blob/main/results/figura_8_20.png) · [Sfoglia le slide](https://github.com/AZenitXL/metodi-computazionali-gas-serra/blob/main/presentazione/CO2-e-combustibili-fossili.pdf)

</details>

<details>
<summary>⚡ <b>Due fibre partono da −14 e −13,9 mV. Quale delle due supera 0 mV?</b></summary>

**Solo la seconda**, nella variante `sech` del modello di Morris–Lecar. La prima arriva a −5,73 mV, la seconda a +24,52 mV. Bastano 0,1 mV di differenza all’inizio per separare i due picchi di oltre 30 mV.

Con la formula del libro per il tempo di apertura dei canali del potassio, entrambe restano sotto zero. [Confronta le due simulazioni](https://github.com/AZenitXL/metodi-computazionali-gas-serra/blob/main/results/figura_8_23.png)

</details>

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
