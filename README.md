# www.sutura.lt

UAB „Sutura“ statinis tinklapis [www.sutura.lt](https://www.sutura.lt), talpinamas GitHub Pages.

- `index.html`: pradinis puslapis lietuvių kalba.
- `en/index.html`, `ru/index.html`: tas pats puslapis anglų ir rusų kalbomis.
- `lt/index.html`: nukreipimas iš senojo adreso `/lt` į pradinį puslapį.
- `404.html`: klaidos puslapis.
- `css/style.css`: stiliai. Dizaino idėja: „sutura“ lotyniškai yra siūlė, todėl puslapis – tamsiai mėlynas darbo rūbų audinys, susiūtas oranžiniu siūlu. Šriftai tik sisteminiai, skriptų nėra.
- `img/striuke.svg`: darbo striukės brėžinys puslapio viršuje (be tekstų, vienas visoms kalboms).
- `favicon.svg`: piktograma.
- `img/saugojimas.png`: daiktų saugojimo kortelės paveikslėlis (tas pats kaip `saugok.sutura.lt` logotipas).
- `img/`: dalijimosi paveikslėliai (`og-lt.png`, `og-en.png`, `og-ru.png`, 1200 × 630) ir `apple-touch-icon.png`. Sugeneruoti skriptu (naudoja `img/striuke.svg`), rankomis neredaguojami.
- `robots.txt`, `sitemap.xml`: paieškos sistemoms.
- `.nojekyll`: išjungia Jekyll, failai atiduodami tokie, kokie yra.

Diegimas: kiekvienas `push` į šaką `main` automatiškai atnaujina tinklapį (GitHub Pages, „Deploy from a branch“, `main`, šakninis katalogas). Kompiliavimo žingsnio nėra.

Keičiant tekstą reikia pakeisti visus tris kalbų failus. Keičiant CSS reikia padidinti versijos numerį nuorodoje `css/style.css?v=3` visuose HTML failuose.

Peržiūra kompiuteryje: atidaryti `index.html` naršyklėje.
