Programmet Azure Storage Explorer är en produkt fri att ladda ned från Microsoft och använda mot Azure plattformen. För applikationen ”Hitta din vallokal” använder vi denna produkt för att ladda upp den initiala datan som processats fram från källdatafilerna. Produkten används också för att förändra i datan om detta behov uppstår efter uppladdning.

**Initial uppladdning**  

Starta Azure Storage Explorer och logga in med en användare som har behörighet mot resursen rostastockholmdata. Leta upp storage rostastockholmdata under ”Microsoft Azure Enterprise”, Storage Accounts. Ställ dig på den tabell som datan ska laddas in i, klicka på import och välj den fil som ska laddas upp. Det är viktigt att de csv-filer som laddas upp har det format som exempelfilerna under https://github.com/consid/Hitta-din-vallokal/tree/master/Grunddata.Processing har.

![Storage1](https://github.com/consid/Hitta-din-vallokal/blob/master/Documentation/Images/AzureStorageImage1.png)

**Förändra i uppladdad data**  

Det finns tre datafiler uppladdade till Azure Storage. 

AdressValdistrikt : Folkbokföringsadresser kopplade till valdistrikt  
VallokalerValdagen : Vallokaler på valdagen med adresser, valdistrikt och geografisk position    
LokalerFortid : Lokaler för förtidsröstning med adresser, geografisk position och öppettider   

Två av dessa är möjliga att förändra datan i efter uppladdning. AdressValdistrikt ska aldrig ändras eftersom den visar de faktiska folkbokföringsadresser och valdistrikt som finns.

VallokalerValdagen och LokalerFortid kan dock uppdateras om behov uppstår att ändra i vallokalsinformationen efter att uppladdning skett. Denna data når man genom att starta Azure Storage Explorer och logga in med en användare som har behörighet mot resursen rostastockholmdata. Leta upp storage rostastockholmdata under ”Microsoft Azure Enterprise”, Storage Accounts i navigeringen och klicka på den tabell som ändringen ska göras i, ex. VallokalerValdagen

![Storage2](https://github.com/consid/Hitta-din-vallokal/blob/master/Documentation/Images/AzureStorageImage2.png)

Vallokalerna för valdagen är alltid kopplade till ett valdistriktsid (heter Rowkey i den uppladdade datan), valdistriktets namn framgår också i datan. Efter att man ställt sig på tabellen VallokalerValdagen i navigeringen så letar man upp det valdistrikt där ändringen av vallokal ska göras. Ska en vallokal ändras för ett valdistrikt ställer man sig på det distriktet och trycker på Edit. Alla fält visas då i en editor och gör det möjligt att ändra i datan. Observera att även Latitud och Longitud ska anges eftersom vallokalens position ska visas på karta. Det finns många internettjänster tillgängliga där man kan få fram denna information ex. https://www.latlong.net/ där man anger adress, ort och ev. land och sedan låter tjänsten visa Latitud och Longitud.

![Storage3](https://github.com/consid/Hitta-din-vallokal/blob/master/Documentation/Images/AzureStorageImage3.png)

På samma sätt kan man ändra vallokalerna för förtidsröstning. Man ställer sig på tabellen LokalerFortid och väljer sedan den lokal man vill ändra. Här är inte lokalerna kopplade till ett distrikt så man väljer den lokal som ska ändras och byter ut uppgifterna som ska ändras genom att trycka på Edit-knappen. Observera att här finns alla öppettider också registrerade, så ska de ändras måste man gå igenom de också. Det finns en kolumn för varje dag gällande de sista 19 dagarna innan valdagen.  Det är viktigt att öppettiderna registreras med det format som gäller. Formatet är enligt detta exempel : 2018-08-27T10:30:00/2018-08-27T19:15:00 . Detta betyder att lokalen har öppet den 27/8 2018 mellan 10:30 – 19:15. Se till att även få specialtecknen rätt , alltså T och / är också viktigt att få med. Även för LokalerFortid  måste Latitud och Longitud anges eftersom kartpositioner ska visas. 

Det går också att ta bort en lokal med Delete knappen och även lägga till en lokal med Add. Vid tillägg måste man även registrera PartitionKey (Anges som den första siffran i RowKey) och RowKey som är id för valdistrikt i VallokalerValdagen och id för lokal i LokalerFortid.
