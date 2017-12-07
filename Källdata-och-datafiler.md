**INLEDNING**  

Datafiler från ett antal olika källor behövs för att få applikationen att fungera. Datafiler har inhämtats från Valnämnden, Valmyndigheten, Stadsbyggnadskontoret och Sweco för att få fram den data som krävs för att applikationen ska fungera. Dessa datafiler processas i ett antal steg för att få fram nya datafiler som har rätt innehåll och format för att kunna laddas upp och lagras i Azure Storage. Nedan beskrivs de datafiler som behövs och processen för att omvandla dem och få en fungerande applikation.

**KÄLLDATAFILER**  

**Folkbokföringsadresser** 
Data över alla folkbokföringsadresser och vilka fastigheter dessa adresser finns på.

**Fastigheter och valdistrikt**  
Data över alla fastigheter och vilka valdistrikt dessa fastigheter tillhör.

**Vallokaler för valdagen**  
Data för vallokalerna för röstning på valdagen innehållande lokalernas namn, adresser och vilka valdistrikt de gäller för. Denna fil har tagits fram av Valnämnden och Valmyndigheten.

**Lokaler för förtidsröstning**  
Data för röstningslokalerna för förtidsröstning innehållande lokalernas namn och adresser. Denna fil har tagits fram av Valnämnden.

**Öppettider för förtidsröstning**  
Röstningslokalerna för förtidsröstning har öppet ca. 3 veckor innan valdagen. Vallokalerna har olika öppettider och dessa tider kan visas i applikationen när man valt en vallokal. Valnämnden har tagit fram en fil över vilka öppettider som gäller för varje lokal.

**PROCESSA KÄLLDATAFILERNA**  

**Folkbokföringsadresser och valdistrikt**  
För att få fram den datafil som ska användas för sökningar där en folkbokföringsadress ger ett valdistrikt behöver källdatafilerna med folkbokföringsadresser, fastigheter och valdistrikt slås ihop. Detta gäller alltså filerna beskrivna under Folkbokföringsadresser och Fastigheter och valdistrikt ovan. 

Källdatafilerna är på excel-format och sammanslagningen görs via ett specialgjort exceldokument som innehåller en ”Query” mot källdatadokumenten. Detta dokumentet har de kolumner som behövs för att en uppladdning till Azure ska gå bra. Innan uppladdning skapas en csv-fil via Excels funktion att spara på csv format. Det är alltså csv-filen som sedan laddas upp till Azure storage. För att uppladdningen ska gå bra måste dessutom fältavskiljaren i csv-filen vara ett kommatecken ( , )

Exempel på hur in- och utdatafiler ska se ut för de filer som används av processprogrammet finns på https://github.com/consid/Hitta-din-vallokal/tree/master/Grunddata.Processing

Den slutliga csv-filen laddas upp till storage resursen rostastockholmdata som AdressValdistrikt

**Vallokaler för valdagen**  
Datafilen för vallokalerna på valdagen ska innehålla geografiska koordinater. Adresserna från källdatan kan innehålla information som gör det svårt för Google maps att tolka, därför läggs även ”rena” adresser till i datan för att de ska fungera bra att använda vid sökning mot Google maps. För att ta fram denna datafil behöver källdatafilen som beskrivs under Vallokaler för valdagen processas av ett specialskrivet program. Innan programmet körs måste man se till att sökvägar till indatafilen (källdatafilen) och utdatafilen är satta i programmets App.config. Observera att namnsättningen på kolumnerna är viktiga, dessa måste följa den namnsättning som exempelfilerna i git har. Programmet skapar inte själva utdatafilen utan en tom utdatafil (med kolumnrubriker men ingen data) ska läggas på plats innan man startar programmet. Programmet fyller sedan utdatafilen med data.

Efter att programmet fyllt utdatafilen kontrolleras att alla vallokaler fått geografiska positioner, saknas positioner så loggas ett meddelande i fälten för longitud och latitud i utdatafilen. I så fall måste adressinformationen i indatafilen kontrolleras och man får göra en ny körning. Efter detta tar man en kopia på utdatafilen och lägger till kolumnen PartitonKey med tillhörande fältformel samt byter namn på Valdistrikt_id till RowKey (se exempelfil på git). Dessa ändringar görs för att sökningarna ska fungera bra i Azure. Innan uppladdning skapas en csv-fil via Excels funktion att spara på csv format. För att uppladdningen ska gå bra måste dessutom fältavskiljaren i csv-filen vara ett kommatecken ( , )  

Exempel på hur in- och utdatafiler ska se ut för de filer som används av processprogrammet finns på https://github.com/consid/Hitta-din-vallokal/tree/master/Grunddata.Processing

Den slutliga csv-filen laddas upp till storageresursen rostastockholmdata som VallokalerValdagen

**Röstningslokaler för förtidsröstning med öppettider**  
Datafilen för röstningslokalerna för förtidsröstning ska innehålla geografiska koordinater. Dessutom läggs även här till ”rena” adresser i datan för att de ska fungera bra att använda vid sökning mot Google maps (se "Vallokaler för valdagen") . Vallokalerna som öppnar ca. 3 veckor innan valdagen har dessutom separata öppettider som ska vara tillgängliga i applikationen. För att ta fram denna datafil behöver källdatafilerna som beskrivs under  "Lokaler för förtidsröstning" och "Öppettider för förtidsröstning" processas av specialskrivna program.

Man börjar med att processa lokalerna för att få fram geografiska koordinater och ”rena” adresser. Innan programmet körs måste man se till att sökvägar till indatafilen (källdatafilen) och utdatafilen är satta i programmets App.config. Observera att namnsättningen på kolumnerna är viktiga, dessa måste följa den namnsättning som exempelfilerna i git har. Programmet skapar inte själva utdatafilen utan en tom utdatafil (med kolumnrubriker men ingen data) ska läggas på plats innan man startar programmet. Programmet fyller sedan utdatafilen med data.

Efter detta måste även källdatafilen för öppettiderna processas för att skapa en datafil med ett format som är anpassat för applikationen. Innan programmet körs måste man även här se till att sökvägar till indatafilen (källdatafilen) och utdatafilen är satta i programmets App.config. Observera att namnsättningen på kolumnerna är viktiga, dessa måste följa den namnsättning som exempelfilerna i git har. Programmet skapar inte själva utdatafilen utan en tom utdatafil (med kolumnrubriker men ingen data) ska läggas på plats innan man startar programmet. Programmet fyller sedan utdatafilen med data. Kontrollera att tiderna är skrivna som decimaltal i den indatafil som används. Exempelvis ska kl 11:15 vara skrivet decimalt som 11.25 och 11:30 som 11.5. I utdatafilen gör programmet om dessa till ett nytt format, exempelvis 11:15:00 om indatan är 11.25.

När både lokalerna och öppettiderna är processade ska dessa utdatafiler slås ihop till en gemensam datafil. Datafilerna är på excel-format och sammanslagningen görs via ett specialgjort exceldokument som innehåller en ”Query” mot de processade dokumenten. Det dokumentet har de kolumner som behövs för att en uppladdning till Azure ska gå bra. Innan uppladdning skapas en csv-fil via Excels funktion att spara på csv format. Det är alltså csv-filen som sedan laddas upp till Azure storage. För att uppladdningen ska gå bra måste dessutom fältavskiljaren i csv-filen vara ett kommatecken ( , )

Exempel på hur in- och utdatafiler ska se ut för de filer som används av processprogrammet finns på nedan mappar :  
https://github.com/consid/Hitta-din-vallokal/tree/master/Grunddata.Processing/FortidGeoCodeApp/ExcelFiles
https://github.com/consid/Hitta-din-vallokal/tree/master/Grunddata.Processing/FortidsOppettiderApp/ExcelFiles
https://github.com/consid/Hitta-din-vallokal/tree/master/Grunddata.Processing/FortidGeoOppettiderMerge

Den slutliga csv-filen laddas upp till storageresursen rostastockholmdata som LokalerFortid
