# Latvijas Ziemas kauss

XIV Latvijas Ziemas kauss medību šaušanā ar pneimatiskajiem ieročiem (2026/2027). Publiskā lapa: https://ziemaskauss.sk10.lv

- `index.html` ir visa lapa: SK10 (skrejošā mežacūka) posmu rezultāti, sezonas kopvērtējums, tiesnešu ievade un reģistrācija.
- Dati glabājas Firebase projektā `ziemas-kauss` (Firestore, ES reģions). Lapā redzamā Firebase konfigurācija ir publiski identifikatori, piekļuvi nosaka `firestore.rules`.
- `firestore.rules` ir konsolē publicēto drošības noteikumu kopija.
- Lapa tiek publicēta ar GitHub Pages no zara `main`.
