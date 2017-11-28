**Inledning**  
Datafiler från ett antal olika källor behövs för att få applikationen att fungera. Datafiler har inhämtats från Valnämnden, Valmyndigheten, Stadsbyggnadskontoret och Sweco för att få fram den data som krävs för att applikationen ska fungera. Dessa datafiler processas i ett antal steg för att få fram nya datafiler som har rätt innehåll och format för att kunna laddas upp och lagras i Azure Storage. Nedan beskrivs de datafiler som behövs och processen för att omvandla dem och få en fungerande applikation.

**Källdatafiler**

*Folkbokföringsadresser*  
Data över alla folkbokföringsadresser och vilka fastigheter dessa adresser finns på.

*Fastigheter och valdistrikt*  
Data över alla fastigheter och vilka valdistrikt dessa fastigheter tillhör.

*Vallokaler för valdagen*  
Data för vallokalerna för röstning på valdagen innehållande lokalernas namn, adresser och vilka valdistrikt de gäller för. Denna fil har tagits fram av Valnämnden och Valmyndigheten.

*Lokaler för förtidsröstning*  
Data för röstningslokalerna för förtidsröstning innehållande lokalernas namn och adresser. Denna fil har tagits fram av Valnämnden.

*Öppettider för förtidsröstning*  
Röstningslokalerna för förtidsröstning har öppet ca. 3 veckor innan valdagen. Vallokalerna har olika öppettider och dessa tider kan visas i applikationen när man valt en vallokal. Valnämnden har tagit fram en fil över vilka öppettider som gäller för varje lokal.

**Processa källdatafilerna**  
*Folkbokföringsadresser och valdistrikt*
För att få fram den datafil som ska användas för sökningar där en folkbokföringsadress ger ett valdistrikt behöver källdatafilerna med folkbokföringsadresser, fastigheter och valdistrikt slås ihop. Detta gäller alltså filerna beskrivna under Folkbokföringsadresser och Fastigheter och valdistrikt ovan. 

Källdatafilerna är på excel-format och sammanslagningen görs via ett specialgjort exceldokument som innehåller en ”Query” mot källdatadokumenten. Detta dokumentet har de kolumner som behövs för att en uppladdning till Azure ska gå bra. Innan uppladdning skapas en csv-fil via Excels funktion att spara på csv format. Det är alltså csv-filen som sedan laddas upp till Azure storage. För att uppladdningen ska gå bra måste dessutom fältavskiljaren i csv-filen vara ett kommatecken ( , )

Exempel på hur in- och utdatafiler ska se ut för de filer som används av processprogrammet finns på nedan mapp i Git :
rosta-stockholm\Grunddata.Processing\AdressValdistriktMerge

Den slutliga csv-filen laddas upp till storage resursen rostastockholmdata som AdressValdistrikt
