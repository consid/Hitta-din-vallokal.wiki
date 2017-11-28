Efter att processningen av källdatafilerna är klar och uppladdade till Microsoft Azure är systemet helt molnbaserat. Alla Azure resurser som behövs har samlats på Stockholms stads Azure platform i resursgruppen “Rosta Stockholm”. I denna resursgrupp ingår nedan resurser.

**Resource rostastockholmdata**  

Storageresurs som innehåller den data som används av applikationen.

AdressValdistrikt : Folkbokföringsadresser kopplade till valdistrikt  
VallokalerValdagen : Vallokaler på valdagen med adresser, valdistrikt och geografisk position    
LokalerFortid : Lokaler för förtidsröstning med adresser, geografisk position och öppettider   

![Storage](https://github.com/consid/Hitta-din-vallokal/blob/master/Documentation/Images/AzureResourceImage1.png)

**Resource rostastockholm95f**  

Storageresurs som innehåller samtliga filer tillhörande webapplikationen. Vid förändringar av webapplikationen görs alltså deploy genom att kopiera webapplikationen från utvecklingsmiljön till denna storage. Observera att om deployen ska slå igenom direkt måste även purge genomföras på cdn:et. Innan deploy körs även ett Powershellscript som anpassar webapplikationen från utvecklingsmiljön så att den kan köras från ett storage. Scriptet tar bort beroendet till php som används vid utvecklingen. Scriptet versionshanterar även javascript anropen så att inte cachetömningar behöver göras på användarnas klienter vid förändringar i scripten.

![Storage2](https://github.com/consid/Hitta-din-vallokal/blob/master/Documentation/Images/AzureResourceImage2.png)