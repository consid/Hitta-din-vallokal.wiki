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

**Resource rosta-stockholm-api**  

Azure functions resurs som innehåller de funktioner applikationen anropar för att göra sökningar i datan. Vid förändringar i dessa funktioner görs alltså deploy till denna resurs. Dessa deployer görs direkt från Visual Studio 2017.

![Storage3](https://github.com/consid/Hitta-din-vallokal/blob/master/Documentation/Images/AzureResourceImage3.png)

**Resource CDN och rostastockholm**  

CDN och Endpoint resurser som distribuerar ut webapplikationen som finns lagrad i storage resursen rostastockholmab95f. Här finns även HTTPS certifikatet deployat för de båda domänerna rostaistockholm.se och röstaistockholm.se. Vid deploy av webapplikationen till resursen rostastockholmab95f så måste en purge genomföras i CDN:et om ändringen ska slå igenom direkt. Vid leveranser så verkar det även som om berörda filer måste namnges vid purgen för att det ska slå igenom snabbt. Vi har upplevt att ”Purge All” inte verkar slå igenom direkt.

![Storage4](https://github.com/consid/Hitta-din-vallokal/blob/master/Documentation/Images/AzureResourceImage4.png)
![Storage5](https://github.com/consid/Hitta-din-vallokal/blob/master/Documentation/Images/AzureResourceImage5.png)
