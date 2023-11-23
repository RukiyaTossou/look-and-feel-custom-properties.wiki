# Analyseren
Ik ben met de code van de living styleguide gaan kijken welke elementen in css als custom propertie kunnen worden geschreven. Zelf heb ik gewerkt aan de buttons dus ben ik daarmee begonnen. Ik zag gelijk dat er veel herhalende code was van kleuren waarden. 
Om dat te verbeteren moet er een root worden gemaakt waarin ik mijn custom properties kan in zetten zodat ik allen maar variables voor de kleuren kan gebruiken.

# ontwerp/bouwen
## oude css code buttons

![image](https://github.com/RukiyaTossou/look-and-feel-custom-properties/assets/114156045/2f2e5064-a7bd-42e2-8df7-191640e93443)

je ziet hier dus dat er geen custom properties worden gebruikt.

## huidige css voor buttons met custom properties 
**kleuren**
Ik heb dus een `:root` gemaakt waarin alle kleuren in horen te staan en dus ook de kleuren van de knoppen. Hierdoor kan je de kleurwaarden op één plek aanpassen.
Ik heb geprobeerd om te letten op de naamgeving, namen zoals `--button-red` of `--button-dark` heb ik niet gebruikt.
In plaats daarvan heb ik namen gebruikt die aangeven wat de variabele doet. 
bijvoorbeeld: `--hover-btn-main` dan weet je dat het voor een hover is van een main button.

Ook heb ik comments toegevoegd om aan te geven waar de code van de layout en style moet staan. Voor nu is dat voor mij duidelijk en overzichtelijk, ik denk dat het voor anderen ook duidelijk zal zijn,


![image](https://github.com/RukiyaTossou/look-and-feel-custom-properties/assets/114156045/591c2715-7d4c-4a3b-80c1-6e918cc9adc6)

***

**Padding**

Je kan ook padding in de `:root` zetten, dat heb ik voor tekst en headers gedaan. Nu kan ik in één keer de padding aanpassen voor bijvoorbeeld alle normale tekst.  

**font**

Voor de font zijn er ook custom properties. Bij fonts is het belangrijk dat je fallback fonts hebt. Die zorgen ervoor dat de tekst leesbaar blijft, zelfs als de normale font niet kan worden geladen.

![image](https://github.com/RukiyaTossou/look-and-feel-custom-properties/assets/114156045/2566c39b-6f83-458f-9bd7-c7b63fa12bcd)




***
