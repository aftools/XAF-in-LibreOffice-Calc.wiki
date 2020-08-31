## Beginnen
Een XAF auditfile is een XML bestand met daarin afzonderlijke tabellen. Zie toelichting en specificatie op [Auditfiles.nl](https://www.softwarepakketten.nl/swpakketten/auditfiles/auditfile_financieel.php?bronw=6).
Er zijn (tenminste) twee manieren om een XAF auditfile in LibreOffice-Calc in te lezen:
* Rechtstreeks als XML bestand via 'Gegevens / XML-bron'.  
  Deze methode heeft als nadeel dat elke interne tabel telkens weer opnieuw handmatig moet worden benoemd.  
  Voor de volledigheid beschrijven we deze methode in pagina [XAF inlezen als XML-Bron](https://github.com/aftools/XAF-in-LibreOffice-Calc/wiki/XML_Bron)
* Importeren van met een XML import filter.
  Voordeel is dat de afzonderlijke tabellen in het import-filter zijn beschreven.  
  Gebruik is net zo eenvoudig als 'bestand / openen'. Deze methode beschrijven we hier.
***
## Import filter 'XAF32_Import'
Het import filter 'XAF32_Import' moet éénmalig worden geïnstalleerd, daarna kan het meerdere keren op verschillende XAF auditfiles worden gebruikt.
***
### Installeren
Download het bestand '[XAF32_Import.jar](https://github.com/aftools/XAF-in-LibreOffice-Calc/blob/master/XAF32_import.jar)' van de startpagina.  
In LibreOffice-Calc kiest u in het menu `Extra` / `XML-filterinstellingen ...`. Klik op de knop `Pakket openen ...` en kies het zojuist gedownloade bestand 'XAF32_Import.jar'.  
Calc reageert met de melding `Het XML-filter 'XAF 3.2' is succesvol geïnstalleerd.`  
***
### Open een XAF auditfile in Calc
In LibreOffice-Calc kiest u en het menu `Bestand` / `Openen ...`
Kies een XAF auditfile bestand. Klik op de knop `Alle bestanden (*.*)` en scroll in de keuzelijst naar beneden en kies 'XAF Auditfile Financieel 3.2 (*.xaf)'  
Klik dan op de knop `Openen`
Calc gaat aan het werk en na korte tijd (afhankelijk van de grootte van het XAF bestand) verschijnen verschillende werkbladen met de gegevens uit de tabellen van het XAF bestand.  


 (ToDo: nog aanvullen ..... )

 



