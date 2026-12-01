# Atlas de genetică a culorilor la Berbecul German — atlas interactiv

Deschide `index.html` în browser sau publică întregul director `atlas_interactiv` pe GitHub Pages. Păstrează structura
fișierelor.

## Manuscris

Pagina Manuscris afișează direct PDF-ul publicat de autor, folosind
`https://drive.google.com/file/d/18alGxT5-2mG2G8Ywq7sDnCApWAu628qr/preview`. Nu este o listă de fișiere. Funcționează cu
internet și dacă PDF-ul este accesibil vizitatorilor. Butoanele Ecran complet și Deschide separat sunt disponibile.
Interfața nu oferă descărcarea PDF-ului; restricțiile Google Drive rămân aplicabile.

Numai dacă dorești să distribui o copie locală fără protecția Google Drive, pentru modul de carte cu răsfoire în
una/două pagini poți copia PDF-ul în `assets/manuscris/genetica_culorilor.pdf`. Site-ul detectează fișierul automat când
este servit prin HTTP/HTTPS (inclusiv GitHub Pages), iar PDF.js 4.10.38 este încărcat din CDN. În lipsa PDF-ului local
sau dacă PDF.js nu poate fi încărcat, se folosește cititorul Google Drive. Pe telefon se afișează o singură pagină. Nu
există încărcare de fișiere în interfață. Pentru a păstra restricțiile de descărcare, nu publica PDF-ul local.

Pentru testare locală, din directorul proiectului rulează `python3 -m http.server 8000`, apoi deschide
`http://localhost:8000/`.

## Ilustrația En/En

Lecția En utilizează acum `assets/predominant_alb.webp`, ilustrația realistă cu pigmentare neagră redusă, pe fundal
transparent. Aspectul predominant alb nu este suficient pentru confirmarea genotipului.

## Video

Copiază videoclipul în `assets/video/genetica_culorilor.mp4` (nume exact, inclusiv extensia). Playerul îl va încărca
automat când vizitatorul deschide pagina Video. Recomandat MP4 cu video H.264 și audio AAC. Nu există controale de
încărcare în interfață.

## Logo

`assets/logo.webp` este fotografia furnizată de autor, decupată la limitele transparenței și redimensionată.

## Alte secțiuni

Lecții, simulator genetic, simulator de încrucișări cu matrice Punnett, atlas fenotipic, galerie și surse. Nu necesită
biblioteci externe pentru simulatoare.
