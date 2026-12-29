<p align="center"><img src="img/ro/antet.svg" width="880" alt="PulsWatt: Vezi cât consumă PC-ul, cât te costă și ce îl încetinește."></p>

<p align="center"><a href="README.md">English</a> · <a href="README.de.md">Deutsch</a> · <b>Română</b></p>

<p align="center"><a href="https://apps.microsoft.com/detail/9PFV5342G3XX"><img src="img/ro/descarca.svg" height="52" alt="Ia-l din Microsoft Store"></a> <a href="https://pulswatt.pages.dev/donate"><img src="img/ro/doneaza.svg" height="52" alt="Donează"></a><br><sub>Gratuit, semnat de Microsoft · Versiunea 0.9.1 beta</sub></p>

**Vezi cât consumă PC-ul, cât te costă și ce îl încetinește.** PulsWatt e o aplicație gratuită pentru Windows care pune la un loc consumul, costul curentului, temperaturile, performanța în jocuri, internetul și starea PC-ului, pe înțelesul tuturor.

<p align="center"><a href="https://pulswatt.pages.dev/video/pulswatt-ro.mp4"><img src="img/clip-ro.webp" width="880" alt="PulsWatt în 48 de secunde"></a><br><sub><a href="https://pulswatt.pages.dev/video/pulswatt-ro.mp4">▶ PulsWatt în 48 de secunde</a></sub></p>

## Ce probleme rezolvă

| Întrebarea | Unde îți răspunde PulsWatt |
|---|---|
| Cât mă costă PC-ul pe lună? | Istoric: costul pe zile și pe luni, estimarea lunii și cât din el înseamnă jocuri. |
| De ce a sacadat jocul aseară? | Rapoarte: fiecare sesiune e salvată, cu sacadările, ce a limitat FPS-ul și ce program a încurcat. |
| E normală temperatura asta? | Acasă: comparată cu limita modelului tău de procesor și de placă video. |
| Ce s-a schimbat de când mergea bine? | Cronologie: temperaturi, jocuri, erori Windows, drivere schimbate și întreruperi pe aceeași axă. |
| E de vină routerul sau furnizorul? | Internet: fiecare întrerupere, cu ora și locul în care s-a rupt legătura. |
| Când se umple discul? | Sistem: ce foldere cresc și o dată estimată. |

## De ce a sacadat jocul?

<p align="center"><img src="img/ro/sacadare.svg" width="880" alt="La 19:37 un cadru a durat 150 ms. Raportul găsește tiparul. Îl închizi și joci din nou. Și știi cât a costat"></p>

## Trei exemple concrete

**O seară de joc.** PC-ul trage în medie 360 W timp de 1 h 47 min. La 1,32 lei/kWh, sesiunea costă 0,85 lei. Raportul arată 84 FPS în medie, 38 FPS la 1% low și că Blender folosea 31% din procesor în fundal.

**Un PC pornit degeaba.** 19 ore într-o săptămână fără nimeni la el, fără joc, film sau ceva de lucru. PulsWatt arată orele și costul, iar tu hotărăști dacă îl lași să adoarmă.

**Ceva s-a schimbat.** În repaus, procesorul și placa video trag 54 W în loc de 32 W, cât e de obicei. Pagina Acasă te anunță și te trimite la Programe, unde vezi ce rulează.

## Cum arată

### Acasă

Consumul de acum, împărțit pe componente, costul și o listă scurtă cu ce merită atenție.

![Acasă](img/ro/acasa.webp)

### Gaming

FPS, 1% și 0,1% low, timpul pe cadru, sacadările și ce limitează FPS-ul, fără să intre în joc.

![Gaming](img/ro/gaming.webp)

### Rapoarte

După fiecare joc: ce s-a măsurat, cauza probabilă, ce ai de făcut și cum verifici că a mers.

![Rapoarte](img/ro/raport.webp)

### Istoric

Costul pe zile și pe luni, consumul și temperaturile din ultimele 24 de ore și uzura în timp.

![Istoric](img/ro/istoric.webp)

### Cronologie

Tot ce s-a întâmplat, pe aceeași axă. Apeși pe un moment ca să te apropii.

![Cronologie](img/ro/cronologie.webp)

### Analiză AI (opțională)

Citește toate măsurătorile și le explică. Poți pune întrebări sau cere o avertizare cu vorbele tale.

![Analiză AI (opțională)](img/ro/ai.webp)

*Capturile folosesc date de exemplu.*

Mai ai: un widget în trei forme, cu preseturi gata făcute, avertizări, înregistrarea senzorilor, test de viteză, o pagină pentru telefon în rețeaua de acasă și un raport săptămânal. Tu hotărăști ce se întâmplă cu fiecare recomandare, iar ce ignori se poate readuce din Arhivă. Zece teme, un tur scurt la prima deschidere și trei limbi: română, engleză și germană.

## O aplicație în loc de mai multe

<p align="center"><img src="img/ro/programe.svg" width="880" alt="Nouă feluri de programe, o fereastră"></p>

PulsWatt acoperă partea de monitorizare de zi cu zi a acestor programe. Nu înlocuiește tot ce fac ele.

| În loc să deschizi | Pentru | În PulsWatt | Nu acoperă |
|---|---|---|---|
| Task Manager | ce folosește PC-ul | Programe, cu W pe program (estimat) | servicii, utilizatori |
| HWiNFO, HWMonitor | senzori | Senzori, cu minim, medie, maxim și înregistrare | îi citește prin LibreHardwareMonitor |
| MSI Afterburner cu RTSS | FPS și temperaturi pe ecran | Widget și Gaming | overclock, curbe de ventilatoare, exclusive fullscreen |
| CapFrameX | analiza cadrelor | Rapoarte și testul de FPS | unele valori pentru experți |
| CrystalDiskInfo | starea SSD-ului | Sistem | tabelul S.M.A.R.T. brut |
| GlassWire | traficul pe programe | Internet | firewall |
| WinDirStat, TreeSize | folderele mari | Sistem | harta detaliată a fișierelor |
| Event Viewer | programe căzute și erori | Sistem și Cronologie, cu explicații | restul jurnalelor |
| Un tabel pentru factură | costul curentului | Istoric | un contor certificat |

## Merge cu Intel, AMD și NVIDIA

FPS-ul, sacadările, programele, internetul și istoricul merg la fel pe orice PC. Restul depinde de procesor și de placa video.

| Procesor | AMD Ryzen | Intel Core |
|---|---|---|
| Utilizare, în total și pe programe | ✓ citit direct | ✓ citit direct |
| Consum, temperatură, frecvență | ✓ cu LibreHardwareMonitor | ✓ cu LibreHardwareMonitor |
| Consumul fără LibreHardwareMonitor | din Windows, dacă îl dă; altfel estimat | din Windows, dacă îl dă; altfel estimat |
| Încercat pe | un PC real | simulare |

| Placă video | NVIDIA GeForce | AMD Radeon | Intel Arc | Din procesor |
|---|---|---|---|---|
| FPS, 1% low, sacadări | ✓ citit direct | ✓ citit direct | ✓ citit direct | ✓ citit direct |
| Ce limitează FPS-ul | ✓ citit direct | ✓ citit direct | ✓ citit direct | ✓ citit direct |
| Utilizare și memorie video | ✓ citit direct | ✓ citit direct | ✓ citit direct | ✓ citit direct |
| Temperatură | ✓ citit direct | ✓ citit direct | ✓ cu LibreHardwareMonitor | citită direct la AMD |
| Consum | ✓ citit direct | ✓ cu LibreHardwareMonitor | ✓ cu LibreHardwareMonitor | intră la procesor |
| Ce îi limitează frecvența | ✓ citit direct | – nu există | – nu există | – nu există |
| Latența PC-ului, la jocuri cu Reflex | NVIDIA App | – nu există | – nu există | – nu există |
| Încercat pe | un PC real | simulare | simulare | AMD pe un PC real, Intel simulat |

- Fără LibreHardwareMonitor lipsește consumul unei plăci video AMD sau Intel. Totalul și costul sunt atunci mai mici decât cele reale, iar aplicația îți spune asta.
- O placă Radeon RX 6000 sau mai veche spune doar consumul cipului, deci placa întreagă trage mai mult decât se vede.
- „Simulare” înseamnă că aplicația a rulat cu numele de senzori pe care le folosește LibreHardwareMonitor la piesele acelea, nu chiar pe ele.

## Cerințe

- Windows 10 (de la versiunea 1809) sau Windows 11, pe 64 de biți.
- Circa 170 MB pe disc. În fundal, aplicația folosește între 120 și 185 MB de memorie, iar cu fereastra deschisă, între 170 și 210 MB.
- [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/releases), gratuit și separat, pentru temperatura procesorului, ventilatoare, temperatura memoriei RAM și consumul plăcilor video AMD sau Intel. Fără el, PulsWatt merge și îți spune ce lipsește.
- Opțional: NVIDIA App pentru latența PC-ului, la plăcile NVIDIA, și o cheie a ta pentru analiza AI.

> Până acum PulsWatt a rulat pe un singur PC real, cu procesor AMD Ryzen, grafica Radeon din el și o placă video NVIDIA GeForce RTX. Procesoarele Intel, plăcile video separate AMD și Intel și laptopurile au fost doar simulate. De aceea versiunea asta e beta.

## Descărcare

- Doar din Microsoft Store, ca să primești mereu aplicația originală.
- Microsoft semnează pachetul, așa că Windows știe de unde vine.
- Tot Store instalează și actualizările.

Din terminal, tot prin Store:

```powershell
winget install 9PFV5342G3XX --source msstore
```

> Depozitul acesta doar prezintă PulsWatt. Codul sursă nu e publicat și aici nu sunt fișiere de instalare: aplicația se ia numai din Microsoft Store.

## Instalare pas cu pas

1. Instalează PulsWatt din Microsoft Store. Nu cere drepturi de administrator.
2. Descarcă [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/releases) și pornește-l ca administrator.
3. În LibreHardwareMonitor alege Options, Remote Web Server, Run. Portul rămâne 8085. Bifează și Run On Windows Startup.
4. Deschide PulsWatt, citește licența și bifează cele două acorduri. Cardul „Ca să vezi totul” de pe Acasă îți spune ce mai lipsește.
5. Dacă ți-o cere cardul, apasă „Dă dreptul”, ca Windows să permită citirea FPS-ului. Apoi deconectează-te de la Windows și intră din nou.
6. În Setări, pune prețul curentului din factură și puterea și certificarea sursei.
7. Opțional: pornește analiza AI din Setări și pune cheia ta.

## Ce date accesează

<p align="center"><img src="img/ro/flux.svg" width="880" alt="Ce rămâne pe PC și ce pleacă"></p>

Nu are cont, telemetrie sau reclame. Măsurătorile rămân într-un folder pe PC-ul tău.

| Date | Pentru ce | Pleacă de pe PC? |
|---|---|---|
| Senzori, încărcare, timpul pe cadru | consum, temperaturi, FPS | Nu |
| Programele pornite și adresele lor de rețea | cât folosește fiecare | Nu |
| Cât trimite și primește fiecare program | trafic; niciodată conținutul | Nu |
| Jurnalele de erori Windows | ce a căzut și cauza probabilă | Nu |
| Mărimea folderelor de pe discuri | ce crește; fișierele nu sunt deschise | Nu |
| Cursul valutar, doar dacă folosești € sau $ | de la BNR | O cerere simplă, fără date despre tine |
| Testul de viteză, doar la apăsare | server Cloudflare | Date de test |
| Ping, doar dacă scrii o adresă | întreruperi și întârziere | Pachete ping către acea adresă |
| Analiza AI, oprită la început | măsurători, nume de programe, jocuri și foldere mari | Da, la furnizorul ales; vezi înainte textul exact |
| Pagina de telefon, oprită la început | arată valorile de acum | Doar în rețeaua de acasă, necriptat |

## Bine de știut

- Totalul e o estimare. Placa video și procesorul sunt măsurate; RAM-ul, SSD-ul, răcirea și placa de bază sunt calculate. Îl poți calibra cu un wattmetru.
- Nu e un contor certificat, deci nu îl folosi pentru facturare.
- Widgetul nu se vede peste jocuri în exclusive fullscreen. În borderless și windowed merge.
- Nu face overclock și nu controlează ventilatoarele.
- AI-ul poate greși. Cifrele care nu apar în datele măsurate sunt marcate.

## Susține PulsWatt

PulsWatt e gratuit. Dacă îți e de folos, o donație ajută la timpul de lucru și la testele pe alte PC-uri. Nu deblochează nimic: toți primesc aceeași aplicație. Plata se face pe pagina noastră Ko-fi, deci datele cardului nu ajung la noi.

<p align="center"><a href="https://pulswatt.pages.dev/donate"><img src="img/ro/doneaza.svg" height="52" alt="Donează"></a></p>

## Versiunea · Licență

Versiunea exactă e sub numele aplicației și în Setări, „Despre PulsWatt”. Scrie-o când raportezi o problemă.

Gratuit, acasă și la serviciu. Ca să o dai mai departe, trimite linkul din Microsoft Store, nu fișierele. Toate drepturile rezervate. Vezi [licența și termenii](LICENSE), [confidențialitatea](PRIVACY.txt) și [componentele folosite](THIRD-PARTY-NOTICES.txt).

[pulswatt.pages.dev](https://pulswatt.pages.dev/?lang=ro) · [Contact](https://pulswatt.pages.dev/contact.html?lang=ro) · [Ce e nou](CHANGELOG.md)
