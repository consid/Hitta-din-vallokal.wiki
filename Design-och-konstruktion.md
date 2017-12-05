**DESIGN OCH KONSTRUKTION**  

**Design**  
Applikationen följer Stockholms stads styleguide för webapplikationer ( http://styleguide-etjanst.stockholm.se ) . Webapplikationen är responsiv och kan användas från en desktop, surfplatta eller smartphone. 

**Användbarhet**  
Applikationen används för att hitta röstmottagningsställen för förtidsröstning samt vallokaler på valdagen för samtliga röstberättigade i Stockholms stad. Den visar både textuell och kartinformation för användaren. Den textuella informationen innehåller adresser till vallokaler, vilket valdistrikt den röstberättigade tillhör och öppettider för vallokalerna. Kartinformationen visar vallokalernas position på en karta och man kan även få hjälp att hitta vallokalen från sin nuvarande position via en ”Hitta hit” funktion.

**Sökteknik och respons till användaren**  
Applikationen ger en snabb respons till användaren och är enkel att använda. Söker man förtidslokaler presenteras användarens egna position samt ett antal närliggande lokaler och man kan enkelt zooma i kartan för att leta efter fler lokaler. Vid sökning efter vallokal på valdagen skriver användaren sin folkbokföringsadress i en sökruta och applikationen genomför autocomplete sökningar vilket gör att det hela tiden presenteras adressförslag allteftersom användaren skriver sin adress. När användaren ser sin adress bland förslagen och den väljs så visas användarens befintliga position och den vallokal som folkbokföringsadressen tillhör.

**KONSTRUKTION OCH TEKNIKER**  

**Web tekniker**  
Lösningen bygger på moderna och standardiserade metoder för HTML5-, JavaScript- och CSS- implementationer. Applikationen är responsiv för att kunna köras på olika plattformar. Webapplikationen deployas till storage resursen rostastockholmab95f på Azure plattformen.

**Azure Storage och Azure Functions**  
Webapplikationen använder ett koncept kallat ”serverless computing”. Detta innebär kort att det inte finns några servrar, varken att underhålla eller ändra prestanda på (t.ex. mer RAM eller CPU). Webapplikation både lagras och driftas via Azure Blob Storage. På detta sätt använder man Azures större infrastruktur som underliggande platform för maximal prestanda. Azure Functions används sedan för sökningar i datan vilket gör det möjligt att använda Azure plattformens möjligheter till skalning av applikationen. Applikationen skalar automatiskt upp då användningen av applikationen ökar. Även datan för applikationen lagras i Azure storage vilket gör att den ligger skyddad av Azures Active Directory. Bara behöriga användare kan logga in och förändra i datan. Azure funktionerna är utvecklade i Visual Studio 2017 och skrivna i C#. Funktionerna deployas till Azure plattformen direkt från Visual Studio.

**Process av källdata**  
Ett flertal källdatafiler behövs för att skapa den data som krävs för att applikationen ska fungera. Källdatafilerna kommer på Excelformat och tas fram av Valnämnden, Valmyndigheten, Stadsbyggnadskontoret och Sweco. Dessa datafiler behöver dock processas i ett antal steg för att skapa den data som ska laddas upp i Azure och användas av applikationen. Dessa processprogram är utvecklade i Visual Studio och skrivna som Console applikationer i C#. För att kunna exekvera programmen behöver även Office Data Connectivity Components vara installerad på den dator programmen körs i. Finns att ladda ned på http://www.microsoft.com/download/en/confirmation.aspx?id=23734  

**Google Maps**  
Google maps används av webapplikationen för att visa positionerna för vallokalerna på karta samt på vilken position användaren befinner sig i förhållande till vallokalerna. Det finns även en ”Hitta hit” funktion, i detta fall används vallokalernas adresser som webapplikationen skickar till google maps som då kan visa förslag på färdbeskrivningar till vallokalen  

**Underhåll av kod och data**  
Koden versionshanteras i Github. Koden är uppdelad i tre applikationgrupper som ligger under olika mappar på samma repository. Det är webapplikationen, Azure functions samt Grunddata.Processing. Webapplikationen och Azure functions deployas till Azure. Programmen som processar källdatafilerna körs av en systemadministratör innan den initiala uppladdningen av datan görs till Azure. Efter att den initiala uppladdningen gjorts kan interna användare på Valnämnden genomföra ändringar i datan direkt i Azure.
