# Website test
Ik ga de website van mijn oude stage plek Epicwebsites testen. Ik ga testen op de volgende punten:
- Peformance & internet snelheid test
**Hoe kan ik dit testen?**
Via lighthouse

- Muis / trackpad
**Hoe kan ik dit testen?**
Door de pagina te tabben

- Ad blockers / content blockers 
**Hoe kan ik dit testen?**
Ik kan dit testen doormiddel van een adblocker en een popperblocker te gebruiken

## Peformance test & internet snelheid

## internet snelheid
Ik heb dit getest via de developertool, ik heb bij netwerk cache uitgeschakeld en de snelheid naar langzame 3g gezet. 
Ik merkte op dat de website overal al duidelijk ruimte had gereserveerd voor afbeeldingen etc, waardoor de layout niet veel veranderde dit was erg fijn voor het gebruik. Het enige wat wel vervelend kan zijn ids dat formulieren langzaam inladen en daardoor ook helemaal niet te zien zijn misschien is het hier mogelijk om een duidelijke titel te maken bij het kopje waar de formulier is want deze laden wat sneller, dit ontbrak.

## peformance
Ik heb de peformance getest via de developer tool in arc, met lighthouse. Dit ging via de prestatie test. Ik heb dit voor zowel mobile als desktop getest hieronder lees je daar meer over.

### Desktop

De website scoorde 78

![image](https://github.com/Daan645/break-the-web/assets/54812898/447bf3e2-cef4-4208-bdf2-5b05e2689386)

#### Wat kan er verbeterd worden?
**Largest content paint**

Ze hebben een hele grootte div met verschillende afbeeldingen geplaatst dit duurt erg lang om in te laden. Dit heeft veel invloed op de peformance [hier](https://developer.chrome.com/docs/lighthouse/performance/lighthouse-largest-contentful-paint?utm_source=lighthouse&utm_medium=devtools&hl=nl) kun je er meer over lezen.

**Unused javascript**

Er zit javascript in de website die niet gebruikt wordt dit zorgt voor onnodige laadtijd.

**Unused CSS**

Er zit CSS in de website die niet gebruikt wordt dit zorgt voor onnodige laadtijd.

**Te grote DOM structuur**

De DOM structuur is te groot dit zorgt ervoor dat de website langer moet laden. een te grote dom structuur houdt in dat er teveel geneste html elementen in elkaar zijn waardoor de website onnodig belast wordt. [Hier](https://developer.chrome.com/docs/lighthouse/performance/dom-size?utm_source=lighthouse&utm_medium=devtools&hl=nl) kun je er meer over vinden.

**Back / forward cache kan niet worden opgeslagen**

Dit houdt in dat er niet wordt opgeslagen hoe wat er op een pagina stond in het geheugen van je computer. it zou er voor zorgen dat je sneller een pagina inlaadt als je er al een keer bent geweest. [Hier](https://developer.chrome.com/docs/lighthouse/performance/bf-cache?utm_source=lighthouse&utm_medium=devtools&hl=nl) kun je er meer over lezen.

**Image size**
Ze kunnen beter de images naar een andere file type veranderen die kleiner is er zijn veel png's deze zijn erg zwaar om in te laden.

### Mobile
Op mobiel scoorde de site 56

![image](https://github.com/Daan645/break-the-web/assets/54812898/e1adcc2b-d087-4c3d-b956-ead34d62e853)

**Te grote DOM structuur**

De DOM structuur is te groot dit zorgt ervoor dat de website langer moet laden. een te grote dom structuur houdt in dat er teveel geneste html elementen in elkaar zijn waardoor de website onnodig belast wordt. [Hier](https://developer.chrome.com/docs/lighthouse/performance/dom-size?utm_source=lighthouse&utm_medium=devtools&hl=nl) kun je er meer over vinden.

**Minimaliseer het werk van de mainthread**
Veel dingen worden ingeladen van via de mainthread. Als je te veel verkeer via de mainthread wordt de site erg traag. [Hier](https://developer.chrome.com/docs/lighthouse/performance/mainthread-work-breakdown?utm_source=lighthouse&utm_medium=devtools&hl=nl) kun je er meer over lezen.

**Back / forward cache kan niet worden opgeslagen**

Dit houdt in dat er niet wordt opgeslagen hoe wat er op een pagina stond in het geheugen van je computer. it zou er voor zorgen dat je sneller een pagina inlaadt als je er al een keer bent geweest. [Hier](https://developer.chrome.com/docs/lighthouse/performance/bf-cache?utm_source=lighthouse&utm_medium=devtools&hl=nl) kun je er meer over lezen.

**Poor layout shifts**
Dit betekend dat een div te groot is en overlapt dit zorgt voor onnodige vertraging.

## Muis / trackpad
Werkt de website zonder muis / trackpad?

Ik zie dat de website duidelijke focus states heeft en volledig werkt met toetsenbord. Het enige wat ik niet goed aan de website vindt is de active state van de buttons. De button veranderd van kleur maar deze kleur ligt zo dichtbij de zero state dat je bijna niet ziet of deze active is of niet.
![image](https://github.com/Daan645/break-the-web/assets/54812898/de7fdf26-73b1-458c-9652-08d9bc06a08d)

Ook werkt de pop-up voor hun chat niet met tab.

![image](https://github.com/Daan645/break-the-web/assets/54812898/b00b78eb-d20c-4a3a-809c-ac63efa06765)

##Content / adblocker test
Ik test met de adblocker u block origin en de pop-up blocker popper blocker.

Alles blijft het zelfde zelfs de chat pop-up blijft verschijnen, zowel met popper blocker als met adblock tegelijk aan!


