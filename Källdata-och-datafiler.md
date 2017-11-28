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