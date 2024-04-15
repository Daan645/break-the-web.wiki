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
De website scoorde 78

![image](https://github.com/Daan645/break-the-web/assets/54812898/447bf3e2-cef4-4208-bdf2-5b05e2689386)

### Wat kan er verbeterd worden?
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





## Muis / trackpad
Werkt de website zonder muis / trackpad?

Ik zie dat de website duidelijke focus states heeft en volledig werkt met toetsenbord. Het enige wat ik niet goed aan de website vindt is de active state van de buttons. De button veranderd van kleur maar deze kleur ligt zo dichtbij de zero state dat je bijna niet ziet of deze active is of niet.
![image](https://github.com/Daan645/break-the-web/assets/54812898/de7fdf26-73b1-458c-9652-08d9bc06a08d)

Ook werkt de pop-up voor hun chat niet met tab.

![image](https://github.com/Daan645/break-the-web/assets/54812898/b00b78eb-d20c-4a3a-809c-ac63efa06765)

##Content / adblocker test
Ik test met de adblocker u block origin en de pop-up blocker popper blocker.

Alles blijft het zelfde zelfs de chat pop-up blijft verschijnen, zowel met popper blocker als met adblock tegelijk aan!


