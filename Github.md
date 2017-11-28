All programkod tillhörande systemet är versionshanterat på Github i detta repository  
Nedan följer en kort översikt över huvudmapparna i repositoryt

**Grunddata.Processing**  

Innehåller programkod för den processning som behöver göras av källdatafilerna som kommer från Valnämnden, Valmyndigheten, Sweco och Stadsbyggnadskontoret. Innehåller även exempel på hur filerna ska se ut för att kunna behandlas och hur de färdigprocessade filerna ska se ut för att kunna laddas upp i Azure.

**Valnamnden.RostaStockholm.Functions**  

Innehåller programkod för de Azure functions webapplikationen använder som api för att genomföra sökningar i den data som laddats upp till Azure storage.

**web**  

Innehåller programkod för webapplikationen och assets för styling. Här finns även ett Powershellscript som alltid körs innan deploy. Scriptet tar bort beroendet till php som används vid utvecklingen. Scriptet versionshanterar även javascript anropen så att inte cachetömningar behöver göras på användarnas klienter vid förändringar.