# Sammanfattning

Vi använder Javascript för att hämta information från [OpenWeather API](https://openweathermap.org/) och konstruera HTML för att visa väder-rapporter och prognoser om luftföroreningar. Användaren anger namnet på en stad och presenteras med antingen nuvarande väder och femdygnsprognos, eller nuvarande situation med luftföroreningar och en femdygnsprognos. Om mer än en stad matchar angivet sök-kriterie visas första matchningen för nuvarande väder/föroreningar, och upp till fem matchande städer för prognoserna. 

Javascript-koden är uppdelad i en huvudscript-fil (main.js) och tre stycken moduler enligt följande struktur:
* **[api.js](#api-file)** - Innehåller funktioner för att hämta information från olika API endpoints och behandla datan som fås som svar. 
* **[interface.js](#interface-file)** - Innehåller funktioner för att presentera information som mottagits från API-anropsfunktioner i [api.js](#api-file) i HTML-format på webbsidan. Innehåller även funktioner för att växla darkmode på sidan och visa/gömma felmeddelanden. 
* **utilities.js** - Innehåller generella funktioner för standardisering av konstruktion av HTML-element, samt verktygsfunktioner för konvertering av datum och tid.

Filen **[main.js](#main-file)** innehåller event handlers för när användaren interagerar med hemsidan. 


# <a id="api-file">api.js

Modul med funktioner för att hämta ut data om väder och luftföroreningar från OpenWeather API:
https://openweathermap.org/

## <a id="api-getWeatherForecastByCity">function getWeatherForecastByCity(cityName, maxResults = 5)

Funktion som tar namnet på en stad som parameter och hämtar ut 5-dygnsprognos (var 3e timme) för väder för alla städer som matchar det namnet från API. Parametern maxResults begränsar max antal städer resultatet får innehålla. 

### Returvärde
Funktionen returnerar sökresultatet i form av ett Promise: Dess callback-funktion får en array med objekt som argument, där varje objekt motsvarar en stad och innehåller kort information om platsen samt dess väderprognoser.

### Promise Callback
Se [buildWeatherForecastsCallback()](#interface-buildWeatherForecastsCallback) för exempel på callback-funktion.

**Funktionsparameter** - array med Stad-objekt med följande egenskaper:
* **location** -                         objekt med info om platsen vädenprognosen gäller: 
    * **location.cityName** -               namn på staden
    * **location.cityId** -                 OpenWeathers ID-nummer för denna stad
    * **location.countryName** -            namn på landet staden ligger i
    * **location.sunrise** -                tid då solen går upp på platsen
    * **location.sunset** -                 tid då solen går ner på platsen
* **forecasts** -                             objekt där varje prognos-datum är en egenskap (YYYY-MM-DD) som innehåller en array av forecast-objekt med följande egenskaper:
    * **forecasts{yyyy-mm-dd}[#].dateTime** -                datum och tid för denna prognos som text
    * **forecasts{yyyy-mm-dd}[#].date** -                    datum för denna prognos som text (t.ex. 2024-01-10)
    * **forecasts{yyyy-mm-dd}[#].longDate** -                datum i längre format (t.ex. Wednesday, January 10)
    * **forecasts{yyyy-mm-dd}[#].time** -                    klockslag för denna prognos som text (t.ex. 13:30:15)
    * **forecasts{yyyy-mm-dd}[#].timeHour** -                enbart timmen i klockslaget (t.ex. 13)
    * **forecasts{yyyy-mm-dd}[#].timeOfDay** -               tid på dygnet [Day/Night]
    * **forecasts{yyyy-mm-dd}[#].cloudinessPercent** -       molnighet i procent [0-100]
    * **forecasts{yyyy-mm-dd}[#].temperature** -             temperatur i celsius
    * **forecasts{yyyy-mm-dd}[#].temperatureFeelsLike** -    upplevd temperatur pga blåst i celsius
    * **forecasts{yyyy-mm-dd}[#].humidityPercent** -         luftfuktighet i procent [0-100]
    * **forecasts{yyyy-mm-dd}[#].pressure** -                atmosfäriskt lufttryck (hPa)
    * **forecasts{yyyy-mm-dd}[#].visibilityMeters** -        sikt i meter [0-10000]
    * **forecasts{yyyy-mm-dd}[#].windSpeed** -               vindhastighet i meter per sekund
    * **forecasts{yyyy-mm-dd}[#].windSpeedGust** -           vindhastighet i vindbyar i meter per sekund
    * **forecasts{yyyy-mm-dd}[#].windDirectionDegrees** -    vindriktning i grader (Nord = 0, Öst = 90, Syd = 180, Väst 270)
    * **forecasts{yyyy-mm-dd}[#].rainOrSnowChance** -        chans för nederbörd i procent [0-100]
    * **forecasts{yyyy-mm-dd}[#].snowAmount** -              snömängd i mm
    * **forecasts{yyyy-mm-dd}[#].rainAmount** -              regnmängd i mm
    * **forecasts{yyyy-mm-dd}[#].weatherType** -             objekt med följande egenskaper: 
        * **forecasts{yyyy-mm-dd}[#].weatherType.main** -        vädertyp (t.ex "Clouds"), 
        * **forecasts{yyyy-mm-dd}[#].weatherType.description** - kort beskrivning (t.ex "overcast clouds"), 
        * **forecasts{yyyy-mm-dd}[#].weatherType.icon** -        ID för väder-ikon från API utan filändelse och sökväg (t.ex "02n")

### Exempel
Logga temperaturen vid första prognostillfället för 10 januari i första staden vars namn matchar "Stockholm":
``` javascript
getWeatherForecastByCity("Stockholm",1).then((weatherSearchResult) => {
    console.log(weatherSearchResult[0].forecasts["2024-01-10"][0].temperature);
});
```



## <a id="api-getCurrentWeatherByCity">function getCurrentWeatherByCity(cityName, maxResults = 5)

Funktion som tar namnet på en stad som parameter och hämtar nuvarande väder för alla städer som matchar det namnet. Parametern maxResults begränsar max antal städer resultatet får innehålla. 

### Returvärde
Funktionen returnerar sökresultat i form av ett Promise; dess callback-funktion får en array med objekt som argument, där varje objekt motsvarar en stad och innehåller kort information om platsen samt dess nuvarande väder.

### Promise Callback
Se [buildCurrentWeatherCallback()](#interface-buildCurrentWeatherCallback) för exempel på callback-funktion.

**Funktionsparameter** - array med Stad-objekt med följande egenskaper:
* **location** -                         objekt med info om platsen vädenprognosen gäller: 
    * **location.cityName** -               namn på staden
    * **location.cityId** -                 OpenWeathers ID-nummer för denna stad
    * **location.countryName** -            namn på landet staden ligger i
    * **location.sunrise** -                tid då solen går upp på platsen
    * **location.sunset** -                 tid då solen går ner på platsen
* **weather** -                             objekt med väderinformation med följande egenskaper:
    * **weather.date** -                    datum för denna väderrapport som text (t.ex. 2024-01-10)
    * **weather.longDate** -                datum i längre format (t.ex. Wednesday, January 10)
    * **weather.time** -                    klockslag för denna väderrapport som text (t.ex. 13:30:15)
    * **weather.timeHour** -                enbart timmen för väderrapport (t.ex. 13)
    * **weather.cloudinessPercent** -       molnighet i procent [0-100]
    * **weather.temperature** -             temperatur i celsius
    * **weather.temperatureFeelsLike** -    upplevd temperatur pga blåst i celsius
    * **weather.humidityPercent** -         luftfuktighet i procent [0-100]
    * **weather.pressure** -                atmosfäriskt lufttryck (hPa)
    * **weather.visibilityMeters** -        sikt i meter [0-10000]
    * **weather.windSpeed** -               vindhastighet i meter per sekund
    * **weather.windSpeedGust** -           vindhastighet i vindbyar i meter per sekund
    * **weather.windDirectionDegrees** -    vindriktning i grader (Nord = 0, Öst = 90, Syd = 180, Väst 270)
    * **weather.snowAmount** -              snömängd i mm
    * **weather.rainAmount** -              regnmängd i mm
    * **weather.weatherType** -             objekt med följande egenskaper: 
        * **weather.weatherType.main** -        vädertyp (t.ex "Clouds"), 
        * **weather.weatherType.description** - kort beskrivning (t.ex "overcast clouds"), 
        * **weather.weatherType.icon** -        ID för väder-ikon från API utan filändelse och sökväg (t.ex "02n")

### Exempel
Logga temperaturen vid senaste mätning i första staden vars namn matchar "Stockholm":
``` javascript
getCurrentWeatherByCity("Stockholm",1).then((weatherSearchResult) => {
    console.log(weatherSearchResult[0].weather.temperature);
});
```



## <a id="api-getPollutionForecastByCity">function getPollutionForecastByCity(cityName, maxResults = 5)

Funktion som tar namnet på en stad som parameter och hämtar ut 5-dygnsprognos för luftföroreningar för alla städer som matchar det namnet från API. Parametern maxResults begränsar max antal städer resultatet får innehålla. 

### Returvärde
Funktionen returnerar sökresultat i form av ett Promise; dess callback-funktion får en array med objekt som argument, där varje objekt motsvarar en stad och innehåller kort information om platsen samt prognoser om luftföroreningar varje timme i 5 dagar framåt.

### Promise Callback
Se [buildPollutionForecastCallback()](#interface-buildPollutionForecastCallback) för exempel på callback-funktion.

**Funktionsparameter** - array med Stad-objekt med följande egenskaper:
* **location** -                         objekt med info om platsen vädenprognosen gäller med följande egenskaper: 
    * **location.cityName** -               namn på staden
    * **location.country** -                 landskod på landet staden ligger i
    * **location.countryName** -            namn på landet staden ligger i
    * **location.state** -                namnet på den delstat staden ligger i, om relevant.
* **pollution** -                             objekt där varje prognos-datum är en egenskap (YYYY-MM-DD) som innehåller en array med prognos-objekt som innehåller följande egenskaper:
    * **pollution{yyyy-mm-dd}[#].date** -                    datum för denna prognos som text (t.ex. 2024-01-10)
    * **pollution{yyyy-mm-dd}[#].time** -                    tid för denna prognos som text (t.ex. 13:30:15)
    * **pollution{yyyy-mm-dd}[#].longDate** -                datum i längre format (t.ex. Wednesday, January 10)
    * **pollution{yyyy-mm-dd}[#].timeHour** -                enbart timmen för prognosen (t.ex. 13)
    * **pollution{yyyy-mm-dd}[#].qualityIndex** -            samlat omdöme, [1, 2, 3, 4, 5] 1 = Good, 2 = Fair, 3 = Moderate, 4 = Poor, 5 = Very Poor
    * **pollution{yyyy-mm-dd}[#].pollutants** -              objekt med följande egenskaper:
        * **pollution{yyyy-mm-dd}[#].pollutants.co** -        koncentration av kolmonoxid i μg/m3
        * **pollution{yyyy-mm-dd}[#].pollutants.no** -        koncentration av kvävemonoxid i μg/m3
        * **pollution{yyyy-mm-dd}[#].pollutants.no2** -       koncentration av kvävedioxid i μg/m3
        * **pollution{yyyy-mm-dd}[#].pollutants.o3** -        koncentration av ozon i μg/m3
        * **pollution{yyyy-mm-dd}[#].pollutants.so2** -       koncentration av svaveldioxid i μg/m3
        * **pollution{yyyy-mm-dd}[#].pollutants.pm2_5** -     koncentration av fina partiklar i μg/m3
        * **pollution{yyyy-mm-dd}[#].pollutants.pm10** -      koncentration av grova partiklar i μg/m3
        * **pollution{yyyy-mm-dd}[#].pollutants.nh3** -       koncentration av ammoniak i μg/m3

### Exempel
Logga kvalitets-index vid första prognostillfället 10 januari i första staden vars namn matchar "Stockholm":
``` javascript
getCurrentWeatherByCity("Stockholm",1).then((pollutionSearchResult) => {
    console.log(pollutionSearchResult[0].pollution["2024-01-10"][0][0].qualityIndex);
});
```



## <a id="api-getCurrentPollutionByCity">function getCurrentPollutionByCity(cityName, maxResults = 5)

Funktion som tar namnet på en stad som parameter och hämtar data om nuvarande luftföroreningar för alla städer som matchar det namnet. Parametern maxResults begränsar max antal städer resultatet får innehålla. 

### Returvärde
Funktionen returnerar sökresultat i form av ett Promise; dess callback-funktion får en array med objekt som argument, där varje objekt motsvarar en stad och innehåller kort information om platsen data om nuvarande luftföroreningar.

### Promise Callback
**Funktionsparameter** - array med Stad-objekt med följande egenskaper:
Se [buildCurrentPollutionCallback()](#interface-buildCurrentPollutionCallback) för exempel på en callback-funktion.

* **location** -                         objekt med info om platsen vädenprognosen gäller med följande egenskaper: 
    * **location.cityName** -               namn på staden
    * **location.country** -                 landskod på landet staden ligger i
    * **location.countryName** -            namn på landet staden ligger i
    * **location.state** -                namnet på den delstat staden ligger i, om relevant.
* **qualityIndex** -                      samlat omdöme, [1, 2, 3, 4, 5] 1 = Good, 2 = Fair, 3 = Moderate, 4 = Poor, 5 = Very Poor
* **pollutants** -                        objekt med följande egenskaper:
    * **pollution.pollutants.co** -        koncentration av kolmonoxid i μg/m3
    * **pollution.pollutants.no** -        koncentration av kvävemonoxid i μg/m3
    * **pollution.pollutants.no2** -       koncentration av kvävedioxid i μg/m3
    * **pollution.pollutants.o3** -        koncentration av ozon i μg/m3
    * **pollution.pollutants.so2** -       koncentration av svaveldioxid i μg/m3
    * **pollution.pollutants.pm2_5** -     koncentration av fina partiklar i μg/m3
    * **pollution.pollutants.pm10** -      koncentration av grova partiklar i μg/m3
    * **pollution.pollutants.nh3** -       koncentration av ammoniak i μg/m3

### Exempel
Logga nuvarande kvalitets-index i första staden vars namn matchar "Stockholm":
``` javascript
getCurrentWeatherByCity("Stockholm",1).then((weatherSearchResult) => {
    console.log(weatherSearchResult[0].qualityIndex);
});
```

***
# <a id="interface-file">interface.js

Modul med funktioner för att presentera data om väder och luftföroreningar på webbsidan.


## <a id="interface-buildWeatherForecastsCallback">function buildWeatherForecastsCallback(weatherSearchResult)

Callback-funktion för användning med [getWeatherForecastByCity()](#api-getWeatherForecastByCity), bygger HTML-presentation på webbsidan av mottagen data för väderprognoser för städer. Se [getWeatherForecastByCity()](#api-getWeatherForecastByCity) för beskrivning av vad weatherSearchResult-parametern innehåller. 

Varje stad presenteras som en ruta med namn och land överst, följt av väderprognoser grupperade per dag. Hela rutan kan kollapsas och expanderas genom att klicka på stadsnamnet. Listan över prognostillfällen för varje dag kan kollapsas och expanderas genom att klicka på dagens datum.

### Exempel
Presentera femdygnsprognos för städer vars namn matchar "Malmö" på webbsidan.
``` javascript
getWeatherForecastByCity("Malmö").then(buildWeatherForecastsCallback);
```

## <a id="interface-buildCurrentWeatherCallback">function buildCurrentWeatherCallback(weatherSearchResult)

Callback-funktion för användning med [getCurrentWeatherByCity()](#api-getCurrentWeatherByCity), bygger HTML-presentation på webbsidan av mottagen data för nuvarande väder i städer. Se [getCurrentWeatherByCity()](#api-getCurrentWeatherByCity) för beskrivning av vad weatherSearchResult-parametern innehåller. 

Varje stad presenteras som en ruta med namn och land överst, följt av nuvarande väder på stället. Hela rutan kan kollapsas och expanderas genom att klicka på stadsnamnet. 

### Exempel
Presentera nuvarande väder i första staden vars namn matchar "Malmö" på webbsidan.
``` javascript
getCurrentWeatherByCity("Malmö", 1).then(buildCurrentWeatherCallback);
```

## <a id="interface-buildCurrentPollutionCallback">function buildCurrentPollutionCallback(pollutionData)

Callback-funktion för användning med [getCurrentPollutionByCity()](#api-getCurrentPollutionByCity), bygger HTML-presentation på webbsidan av mottagen data om aktuella luftföroreningar för städer. Se [getCurrentPollutionByCity()](#api-getCurrentPollutionByCity) för beskrivning av vad pollutionData-parametern innehåller. 

Varje stad presenteras som en ruta med namn och land överst, nuvarande mängder luftföroreningar. Hela rutan kan kollapsas och expanderas genom att klicka på stadsnamnet.

### Exempel
Presentera information om aktuella luftföroreningar i första staden vars namn matchar "Malmö" på webbsidan.
``` javascript
getCurrentPollutionByCity("Malmö", 1).then(buildCurrentPollutionCallback);
```

## <a id="interface-buildPollutionForecastCallback">function buildPollutionForecastCallback(pollutionCities)

Callback-funktion för användning med [getPollutionForecastByCity()](#api-getPollutionForecastByCity), bygger HTML-presentation på webbsidan av mottagen data om 5-dygnsprognoser för luftföroreningar i städer. Se [getPollutionForecastByCity()](#api-getPollutionForecastByCity) för beskrivning av vad pollutionCities-parametern innehåller. 

Varje stad presenteras som en ruta med namn och land överst, följt av prognoser över luftföroreningar grupperade per dag. Hela rutan kan kollapsas och expanderas genom att klicka på stadsnamnet. Listan över prognostillfällen för varje dag kan kollapsas och expanderas genom att klicka på dagens datum.

### Exempel
Presentera information om förutspådda luftföroreningar för nästkommande 5 dagar i städer vars namn matchar "Malmö" på webbsidan.
``` javascript
getPollutionForecastByCity("Malmö").then(buildPollutionForecastCallback);
```

## <a id="interface-showErrorMessage">function showErrorMessage(errorText)

Visa felmeddelande för användaren på webbsidan. Parametern errorText är felmeddelandet som skall visas. 

## <a id="interface-clearErrorMessages">function clearErrorMessages()

Ta bort eventuella felmeddelanden som visas för användaren på webbsidan.

## <a id="interface-toggleDarkMode">function toggleDarkMode(enableDarkMode)

Aktivera/deaktivera darkmode på webbsidan beroende på parametern enableDarkMode [true, false].


***

# <a id="main-file">main.js

Huvudscript för sidan som främst innehåller event-handlers för när användaren interagerar med sidan. Ställer även in standardvärde för dark/light-mode beroende på användarens inställning i operativsystemet. 

## Submit-handler för #homeform form

Hanterar sökformulär för vädersökning. 

Anropar [getWeatherForecastByCity()](#api-getWeatherForecastByCity) för att hämta ut nuvarande väder för den första staden som matchar användarens sökning från API, och skickar dem till [buildCurrentWeatherCallback()](#interface-buildCurrentWeatherCallback) för att presentera dem på sidan.

Anropar även [getWeatherForecastByCity()](#api-getWeatherForecastByCity) för att hämta ut väderprognoser för städer som matchar användarens sökning från API, och skickar dem till [buildWeatherForecastsCallback()](#interface-buildWeatherForecastsCallback) för att presentera dem på sidan.

## Submit-handler för #pullutionform form

Hanterar sökformulär för sökning på luftföroreningar.

Anropar [getCurrentPollutionByCity()](#api-getCurrentPollutionByCity) för att hämta ut data om luftföroreningar från den första staden som matchar användarens sökning från API, och skickar dem till [buildCurrentPollutionCallback()](#interface-buildCurrentPollutionCallback) för att presentera resultatet på sidan. 

Anropar också [getPollutionForecastByCity()](#api-getPollutionForecastByCity) för att hämta en 5-dygnsprognos över luftföroreningar i städer som matchar användarens sökning från API, och skickar dem till [buildPollutionForecastCallback()](#interface-buildPollutionForecastCallback) för att presentera dem på sidan.

## Click-handler för länkar i #headernav navigationsmeny

Växlar vilken sektion av sidan som är synlig beroende på vilken navigationslänk användaren har klickat på och stänger menyn (i mobilläge).

## Click-handler för knapp #darkmodebutton

Växlar mellan dark-mode och light-mode för sidans layout. 

## Change-handler för media "prefers-color-scheme: dark"

Växlar dark/light-mode så den motsvarar operativsystemets inställning om användaren ändrar det med sidan uppe.

## Submit-handler för #contactform

Simulerar att användaren skickat ett kontaktmeddelande. Visar ett tack-meddelande för användaren och tömmer inmatningsfälten.