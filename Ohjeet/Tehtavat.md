# AWK-tehtävät

> **Huom:** Tekoälyapurit (Copilot, Claude, ChatGPT, Codeium ym.) eivät ole tässä harjoituksessa sallittuja. Tarkoitus on oppia Linux-komentorivin käyttöä itse.

> **Vinkki:** `data/users.csv` käyttää puolipistettä `;` erottimena. Käytä `awk -F';'`. `data/survey.csv` käyttää pilkkua `,`.

Seuraavat tehtävät — vastaukset jätetty pois.

1. Tulosta etunimi ja puhelinnumero tiedostosta data/users.csv
2. Tulosta vain käyttäjien etunimi ja osoite tiedostosta data/users.csv
3. Tulosta kaikkien naimisissa (Married) olevien nimet tiedostosta data/users.csv
4. Tulosta nimi, katuosoite ja maa tiedostosta data/users.csv ja järjestä maan mukaan
5. Laske montako vastasi Kyllä ja Ei tiedostosta data/survey.csv
6. Laske montako käyttäjää on kustakin maasta tiedostosta data/users.csv
7. Tulosta käyttäjät joiden osoitteessa on P.O. Box tiedostosta data/users.csv
8. Tulosta käyttäjien etunimi, maa ja siviilisääty tiedostosta data/users.csv ja järjestä maan mukaan
9. Laske montako Married, Single ja Common-Law käyttäjää on tiedostossa data/users.csv
10. Tulosta pelkät sähköpostiosoitteet tiedostosta data/users.csv (vain viides kenttä, ohita otsikkorivi)
11. Tulosta log-tiedostosta vain kellonaika ja käyttäjänimi riveistä joissa on User tiedostosta data/log.txt
12. Laske Error-, WARNING- ja INFO-rivien määrät tiedostosta data/log.txt
13. Tulosta rivit joissa on yli 80 merkkiä tiedostosta data/kirja.txt
14. Tulosta jokaisesta rivistä rivinumero ja sanojen määrä tiedostosta data/log.txt
15. Tulosta käyttäjien nimet ja sähköpostit puolipisteellä erotettuna tiedostosta data/users.csv (ohita otsikkorivi)
16. Tulosta tiedostosta data/asiakastiedot.txt rivit jotka sisältävät sanan Asiakas ja näytä rivinumero
17. Tulosta tiedostosta data/users.csv kaikkien kenttien määrä ensimmäiseltä riviltä ja viimeinen kenttä jokaiselta riviltä
18. Tulosta jokaiselta riviltä ensimmäinen ja viimeinen sana tiedostosta data/log.txt
