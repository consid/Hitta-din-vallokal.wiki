Programmet Azure Storage Explorer är en produkt fri att ladda ned från Microsoft och använda mot Azure plattformen. För applikationen ”Hitta din vallokal” använder vi denna produkt för att ladda upp den initiala datan som processats fram från källdatafilerna. Produkten används också för att förändra i datan om detta behov uppstår efter uppladdning.

**Initial uppladdning**  

Starta Azure Storage Explorer och logga in med en användare som har behörighet mot resursen rostastockholmdata. Leta upp storage rostastockholmdata under ”Microsoft Azure Enterprise”, Storage Accounts. Ställ dig på den tabell som datan ska laddas in i, klicka på import och välj den fil som ska laddas upp. Det är viktigt att de csv-filer som laddas upp har det format som exempelfilerna under https://github.com/consid/Hitta-din-vallokal/tree/master/Grundata.Processing har.

![Storage1](https://github.com/consid/Hitta-din-vallokal/blob/master/Documentation/Images/AzureStorageImage1.png)

**Förändra i uppladdad data**  

Det finns tre datafiler uppladdade till Azure Storage. 

AdressValdistrikt : Folkbokföringsadresser kopplade till valdistrikt  
VallokalerValdagen : Vallokaler på valdagen med adresser, valdistrikt och geografisk position    
LokalerFortid : Lokaler för förtidsröstning med adresser, geografisk position och öppettider   

Två av dessa är möjliga att förändra datan i efter uppladdning. AdressValdistrikt ska aldrig ändras eftersom den visar de faktiska folkbokföringsadresser och valdistrikt som finns.

VallokalerValdagen och LokalerFortid kan dock uppdateras om behov uppstår att ändra i vallokalsinformationen efter att uppladdning skett. Denna data når man genom att starta Azure Storage Explorer och logga in med en användare som har behörighet mot resursen rostastockholmdata. Leta upp storage rostastockholmdata under ”Microsoft Azure Enterprise”, Storage Accounts i navigeringen och klicka på den tabell som ändringen ska göras i, ex. VallokalerValdagen

