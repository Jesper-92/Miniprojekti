# Miniprojekti
Palvelinten Hallinta S2026
Projekti on ansible playbook, joka kopioi caddyn tiedostot palvelimeen, käynnistää caddyn uudelleen ja asentaa sekä käynnistää ufw-palomuurin.


<br>
Hakemistorakenne:
<img width="1258" height="319" alt="kuva" src="https://github.com/user-attachments/assets/fcb033ae-334a-4d3d-8582-b4ad22a7e911" />
<br>
<br>
hosts.ini määrittää palvelimen jossa tapahtuu muutoksia.
<br>
<br>
<img width="505" height="120" alt="kuva" src="https://github.com/user-attachments/assets/bf4d8ded-9c29-47ac-941f-e003547a61d9" />
<br>
<br>
Rooli caddy kopioi sivuston tiedostot ja caddyfilen palvelimelle ja käynnistää caddyn jos se oli pois päältä. "Copy website files to server" ja "Copy caddyfile to server" myös ilmoittavat handlerille käynnistys jos ne tekevät muutoksia.
<br>
<br>
<img width="1234" height="471" alt="kuva" src="https://github.com/user-attachments/assets/874d9dce-681f-4cdf-8771-955cfa50ca8e" />
<br>
<br>
Handleri käynnistys käynnistää caddyn uudelleen jos saa ilmoituksen. Tällöin mahdolliset muutokset tulevat heti käyttöön. Uudelleenkäynnistys on toteutettu handlerillä, jotta uudelleenkäynnistystä ei tapahtuisi aina kun playbookki ajetaan.
<br>
<br>
<img width="1255" height="130" alt="kuva" src="https://github.com/user-attachments/assets/955d06d2-87f9-44e1-8953-11bd2a6f5257" />
<br>
<br>
<br>
Rooli ufw asentaa ufw:n, sallii SSH-yhteydet portista 22 ja HTTP-yhteydet portista 80. viimeiseksi se käynnistää ufw:n 
<br>
<br>
<img width="391" height="424" alt="kuva" src="https://github.com/user-attachments/assets/3c752fe9-492d-4191-b4a7-25927fa46169" />
