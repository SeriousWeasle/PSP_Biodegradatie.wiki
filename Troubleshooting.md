# Foutcodes
In dit gedeelte worden de foutcodes die het programma kan geven aan het begin of tijdens een meting.

## Could not write output to csv, make sure other progams are closed
Dit betekent dat het programma niet naar het .csv-bestand in het output-mapje kan schrijven. Dit kan komen doordat er een ander programma openstaat die dit bestand ook aan het gebruiken is. Dit probleem kan verholpen worden door dit andere programma te sluiten, de software bewaart een interne kopie van de data die niet geschreven kon worden voor situaties zoals deze. Als het programma gesloten is en er een nieuwe meting gedaan wordt verschijnen ook alle meetpunten die in de tussentijd gemeten zijn.

### Oplossingen
* Sluit de andere programma's.

## No Serial devices found, retrying...
Dit betekent dat de software de Arduino niet kan vinden. Dit kan komen doordat de Arduino niet aangesloten is of er problemen zijn met de verbinding. Om dit probleem op te lossen zijn er een aantal handelingen die uitgevoerd kunnen worden:
* Kijk of de Arduino met een kabel verbonden is met de computer
* Als de Arduino verbonden was met de computer en de foutmelding zich blijft laten zien, maak zeker dat er niet meerdere instanties van deze software openstaan of dat een ander programma, zoals de Arduino software openstaan. Deze kunnen mogelijk de verbinding bezetten.
* Ontkoppel de Arduino van de computer door de USB-kabel uit de computer te trekken. Verbind deze na een paar seconden weer met de computer.
* Als de foutmelding blijft bestaan, herhaal [deze](https://github.com/SeriousWeasle/PSP_Biodegradatie/#arduino-gedeelte) stappen voor het opzetten van de software. Het kan zijn dat er problemen zijn met de software aan de kant van de Arduino en door de setup voor de Arduino te herhalen kunnen deze mogelijk verholpen worden
* Herstart de computer
* Probeer een andere USB-kabel, mogelijk door problemen met de kabel kan de Arduino geen goede verbinding maken met de computer.

## Device on port (poortnaam) is busy or failed to communicate
De Arduino heeft bij deze foutmelding onverwachte of geen data teruggegeven aan de computer. Om deze foutmelding te verhelpen kunnen de volgende stappen uitgevoerd worden:
* Sluit alle programma's die de Arduino mogelijk ook kunnen gebruiken
* Ontkoppel de USB-kabel naar de Arduino van de computer, en koppel deze na een paar seconden weer met de computer
* Herstart de software
* Als de foutmelding blijft bestaan, herhaal [deze](https://github.com/SeriousWeasle/PSP_Biodegradatie/#arduino-gedeelte) stappen voor het opzetten van de software. Het kan zijn dat er problemen zijn met de software aan de kant van de Arduino en door de setup voor de Arduino te herhalen kunnen deze mogelijk verholpen worden

## Failed to parse measurement, retrying...
Dit betekent dat de data die de Arduino ontvangen heeft incorrect is, dit kan door het heel kort wegvallen van de verbinding of door algemene problemen met het verwerken van de data. Als deze foutmelding zich meer dan 9 keer laat zien, ontkoppel de Arduino van de computer en verbind deze daarna weer. Op de Arduino naast de USB-poort zit ook een knopje, deze Arduino en kan ook gebruikt worden om dit probleem te verhelpen.

## Programma opent niet
Dit kan komen door een aantal verschillende redenen. Hieronder staan een aantal mogelijke oplossingen voor het probleem.
* [Herhaal de stappen voor het installatie-proces voor het computer-gedeelte](https://github.com/SeriousWeasle/PSP_Biodegradatie/#computer-gedeelte). Mogelijk is er iets misgegaan bij het opzetten, door deze stappen nogmaals door te lopen kan dit probleem mogelijk verholpen worden.
* 