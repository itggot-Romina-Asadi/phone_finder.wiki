# Phone Finder
## Av Romina Asadi

### Meny
Något alla mina sidor har gemensamt är att de innehåller menyer som kan navigera dig till sidan du vill till. Dessa har alla en css animation som gör att när muspekaren är över dem så utvidgas de horisontellt. I menyn kan du hitta länkar till alarm-, regel, kontakt-, start- och lägg till regler sidan. Varje val i en meny är begränsad till endast en rad vilket innebär att de kan vara ord eller korta fraser. Man kan även använda sig av ikoner och text som hjälper en, till exempel kortkommandon. Jag har dock valt att hålla mig till ord och korta fraser.

Själva länktexten har en vit skugga som kommer fram vid hover och det finns även kort information om vad du kan hitta på sidan du kommer till.

### Text fields 
https://material.io/guidelines/components/text-fields.html#text-fields-single-line-text-field
På min sida där man lägger till regler så har jag även ett textfält som följer Googles riktlinjer. I dessa fält så kan man skriva in bokstäver, nummer och andra typer av text. Jag har använt mig av ett simpelt textfält utan ikoner. Det som finns är så kallat ”hint text” som berättar för dig vad som förväntas skrivas in, i detta fall ”Regel”. 

Stilen på texten kan variera lite, beroende på texten är ”normal” eller ”dense.” Om den är dense så krävs en mindre padding runtom, och om det är normal så krävs det lite mer padding. 

![](https://github.com/itggot-Romina-Asadi/phone_finder/blob/master/misc/Enradig%20f%C3%A4lt.png)
Detta är ett normalt textfält
(Bildkälla: material.io)

![](https://github.com/itggot-Romina-Asadi/phone_finder/blob/master/misc/Dense%20f%C3%A4lt.png)

Detta är ett dense textfält
(Bildkälla: material.io)

### Dividers
https://material.io/guidelines/components/dividers.html 
Dividers kan ses som en separator i form av en tunn linje med en genomskinlighet på 12% svart eller vit, beroende på om man har ett ljust eller mörkt tema. Dessa tunna linjer hjälper till att organisera en sida och finns i tre olika typer:
-	Full-breed dividers
-	Inset dividers
-	Divider som används med subheaders.

Full-breed dividers används för att separera "distinct content sections" som t.ex listobjekt och/eller namn och mail. Detta är vad jag har valt att använda mig av på min alarmsida för att få en bättre struktur i rutan där man väljer sin favoritsignal.

![](https://github.com/itggot-Romina-Asadi/phone_finder/blob/master/misc/Full-Breed%20divider.png)

(Bildkälla material.io)

Inset dividers separerar på saker som hör ihop som t.ex konversationer och kontakter. Bildexempel på detta finns nedan. 

![](https://github.com/itggot-Romina-Asadi/phone_finder/blob/master/misc/Inset%20divider.png)

(Bildkälla material.io)

Dividers som används med subheaders placeras ovanför denna header för att ”förstärka kontaken mellan subheadern och innehållet nedanför. Bildexempel finns nedanför.

![](https://github.com/itggot-Romina-Asadi/phone_finder/blob/master/misc/Subheader%20divider.png)

(Bildkälla material.io)

### Knappar
På min Phone Finder sida så har jag inte använt mig av särskilt många knappar, utan den enda sidan jag faktiskt har en knapp på är där man lägger till nya regler. Denna knapp följer sidans färgtema och har lite blågröna toner i sig. Sedan när man för muspekaren över den så ökar opacity i ramen och den blir mörkare. 

![](https://github.com/itggot-Romina-Asadi/phone_finder/blob/master/misc/Knapp.png)

![](https://github.com/itggot-Romina-Asadi/phone_finder/blob/master/misc/Knapp%20hover.png)
  
### Lists
https://material.io/guidelines/components/lists.html 
Listor används för att lägga samman saker som hör ihop till en och samma element, t.ex mail. Jag valde att följa Googles stilmall här och använda mig av listor på min alarmsida där man väljer vilken alarmsignal man vill använda sig av. 

Lists består av tiles som fungerar som en container som håller informationen. Dessa kan sedan ha en primär actionknapp och en sekundär, men jag har endast valt att använda mig av text.

### Färger
https://material.io/guidelines/style/color.html#color-color-palette
På denna sida så har jag en färg som sticker ut på "lägg till regel" sidan, och denna färg är från Deep Orange paletten (A100 #FF9E80). Resten av färgerna jag använt ligger alla i samma palett (Teal paletten som man kan hitta på Googles sida).
