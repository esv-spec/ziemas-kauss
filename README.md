# Latvijas Ziemas kauss

XIV Latvijas Ziemas kauss medību šaušanā ar pneimatiskajiem ieročiem (2026/2027). Publiskā lapa: https://ziemaskauss.sk10.lv

- `index.html` ir visa lapa: visu sešu disciplīnu (SP40, SPC40, SPG40, Eiropas zvēri, Snaiperis 25, SK10) posmu rezultāti, sezonas kopvērtējums, tiesnešu ievade un reģistrācija.
- `img/` ir afišu komplekta elementi (silueti, logo) tīmekļa izmērā.
- Dati glabājas Firebase projektā `ziemas-kauss` (Firestore, ES reģions). Lapā redzamā Firebase konfigurācija ir publiski identifikatori, piekļuvi nosaka `firestore.rules`.
- `firestore.rules` ir konsolē publicēto drošības noteikumu kopija.
- Lapa tiek publicēta ar GitHub Pages no zara `main`.
