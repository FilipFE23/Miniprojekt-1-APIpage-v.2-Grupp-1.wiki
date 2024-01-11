# Grupp 1 - WeatherWhizWiki

WeatherWhiz är en app som ger dig möjligheten att söka fram meteorologisk data från geografiska träffpunkter genom sökning på stad eller kommun. Datan hämtas från openweathermap.org-API't. Du kan få fram temperatur, vind, nederbörd och förorenings uppgifter. 

Datan visas i två olika vyer. Den första är den för tillfället gällande prognosen i realtid i relation till användarens sökning och den andra är en 5 dygns prognos. 


    

# Konceptskiss
Apputvecklingen började här och tog sig senare mer konkreta uttryck i form av rollindelningar inom teamet och tillämpningar av lösningar som fick layouten att matcha datan vi fick ut av API'et.

![Koncept #1](https://i.ibb.co/k8JdRtT/IMG-20240110-112555.jpg) ![Koncept #2](https://i.ibb.co/j8MvXmG/IMG-20240110-112614.jpg) ![Koncept #3](https://i.ibb.co/k3Gkf7Z/IMG-20240110-112625.jpg) ![Koncept #4](https://i.ibb.co/C0vGc6k/IMG-20240110-112634.jpg)

# Grafiska riktlinjer

### Typsnitt:
Källa: https://fonts.google.com/specimen/Inter?query=inter

Genomgående typsnitt: Inter

Storlek: Bold and Normal

#e2a266

#3b3b76

### Sociala medier ikoner:

Källa: https://fontawesome.com/search?q=FACE&o=r&m=free

<i class="fa-brands fa-instagram"></i>
<i class="fa-brands fa-facebook"></i>
<i class="fa-brands fa-x-twitter"></i>

Picture (About us)
Källa: https://fastly.picsum.photos/id/93/2000/1334.jpg?hmac=HdhcVTbAYkFCXsu1qBRWeEPiy05Qjc3LbnMWJlfEFjo

### Design draft:
![Design draft #1](https://i.ibb.co/dMN0qLJ/Clipboard-01-10-2024-01.jpg)


# Funktioner

## api.js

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
    * **forecasts.dateTime** -                datum och tid för denna prognos som text
    * **forecasts.date** -                    datum för denna prognos som text (t.ex. 2024-01-10)
    * **forecasts.longDate** -                datum i längre format (t.ex. Wednesday, January 10)
    * **forecasts.time** -                    klockslag för denna prognos som text (t.ex. 13:30:15)
    * **forecasts.timeHour** -                enbart timmen i klockslaget (t.ex. 13)
    * **forecasts.timeOfDay** -               tid på dygnet [Day/Night]
    * **forecasts.cloudinessPercent** -       molnighet i procent [0-100]
    * **forecasts.temperature** -             temperatur i celsius
    * **forecasts.temperatureFeelsLike** -    upplevd temperatur pga blåst i celsius
    * **forecasts.humidityPercent** -         luftfuktighet i procent [0-100]
    * **forecasts.pressure** -                atmosfäriskt lufttryck (hPa)
    * **forecasts.visibilityMeters** -        sikt i meter [0-10000]
    * **forecasts.windSpeed** -               vindhastighet i meter per sekund
    * **forecasts.windSpeedGust** -           vindhastighet i vindbyar i meter per sekund
    * **forecasts.windDirectionDegrees** -    vindriktning i grader (Nord = 0, Öst = 90, Syd = 180, Väst 270)
    * **forecasts.rainOrSnowChance** -        chans för nederbörd i procent [0-100]
    * **forecasts.snowAmount** -              snömängd i mm
    * **forecasts.rainAmount** -              regnmängd i mm
    * **forecasts.weatherType** -             objekt med följande egenskaper: 
        * **forecasts.weatherType.main** -        vädertyp (t.ex "Clouds"), 
        * **forecasts.weatherType.description** - kort beskrivning (t.ex "overcast clouds"), 
        * **forecasts.weatherType.icon** -        ID för väder-ikon från API utan filändelse och sökväg (t.ex "02n")

### Exempel
Logga temperaturen vid första prognostillfället för 10 januari i första staden vars namn matchar "Stockholm":

`getWeatherForecastByCity("Stockholm",1).then((weatherSearchResult) => {`
    `console.log(weatherSearchResult[0].forecasts["2024-01-10"][0].temperature);`
`});`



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

`getCurrentWeatherByCity("Stockholm",1).then((weatherSearchResult) => {`
    `console.log(weatherSearchResult[0].weather.temperature);`
`});`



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
* **pollution** -                             array med prognos-objekt som innehåller följande egenskaper:
    * **pollution.date** -                    datum för denna prognos som text (t.ex. 2024-01-10)
    * **pollution.time** -                    tid för denna prognos som text (t.ex. 13:30:15)
    * **pollution.qualityIndex** -            samlat omdöme, [1, 2, 3, 4, 5] 1 = Good, 2 = Fair, 3 = Moderate, 4 = Poor, 5 = Very Poor
    * **pollution.pollutants** -              objekt med följande egenskaper:
        * **pollution.pollutants.co** -        koncentration av kolmonoxid i μg/m3
        * **pollution.pollutants.no** -        koncentration av kvävemonoxid i μg/m3
        * **pollution.pollutants.no2** -       koncentration av kvävedioxid i μg/m3
        * **pollution.pollutants.o3** -        koncentration av ozon i μg/m3
        * **pollution.pollutants.so2** -       koncentration av svaveldioxid i μg/m3
        * **pollution.pollutants.pm2_5** -     koncentration av fina partiklar i μg/m3
        * **pollution.pollutants.pm10** -      koncentration av grova partiklar i μg/m3
        * **pollution.pollutants.nh3** -       koncentration av ammoniak i μg/m3

### Exempel
Logga kvalitets-index vid första prognostillfället i första staden vars namn matchar "Stockholm":

`getCurrentWeatherByCity("Stockholm",1).then((pollutionSearchResult) => {`
    `console.log(pollutionSearchResult[0].pollution[0].qualityIndex);`
`});`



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

`getCurrentWeatherByCity("Stockholm",1).then((weatherSearchResult) => {`
    `console.log(weatherSearchResult[0].qualityIndex);`
`});`


***
## interface.js

Modul med funktioner för att presentera data om väder och luftföroreningar på webbsidan.


## <a id="interface-buildWeatherForecastsCallback">function buildWeatherForecastsCallback(weatherSearchResult)

Callback-funktion för användning med [getWeatherForecastByCity()](#api-getWeatherForecastByCity), bygger HTML-presentation på webbsidan av mottagen data för väderprognoser för städer. Se [getWeatherForecastByCity()](#api-getWeatherForecastByCity) för beskrivning av vad weatherSearchResult-parametern innehåller. 

Varje stad presenteras som en ruta med namn och land överst, följt av väderprognoser grupperade per dag. Hela rutan kan kollapsas och expanderas genom att klicka på stadsnamnet. Listan över prognostillfällen för varje dag kan kollapsas och expanderas genom att klicka på dagens datum.

### Exempel
Presentera femdygnsprognos för städer vars namn matchar "Malmö" på webbsidan.

`getWeatherForecastByCity("Malmö").then(buildWeatherForecastsCallback);`

## <a id="interface-buildCurrentWeatherCallback">function buildCurrentWeatherCallback(weatherSearchResult)

Callback-funktion för användning med [getCurrentWeatherByCity()](#api-getCurrentWeatherByCity), bygger HTML-presentation på webbsidan av mottagen data för nuvarande väder i städer. Se [getCurrentWeatherByCity()](#api-getCurrentWeatherByCity) för beskrivning av vad weatherSearchResult-parametern innehåller. 

Varje stad presenteras som en ruta med namn och land överst, följt av nuvarande väder på stället. Hela rutan kan kollapsas och expanderas genom att klicka på stadsnamnet. 

### Exempel
Presentera nuvarande väder i första staden vars namn matchar "Malmö" på webbsidan.

`getCurrentWeatherByCity("Malmö", 1).then(buildCurrentWeatherCallback);`

## <a id="interface-buildCurrentPollutionCallback">function buildCurrentPollutionCallback(pollutionData)

Callback-funktion för användning med [getCurrentPollutionByCity()](#api-getCurrentPollutionByCity), bygger HTML-presentation på webbsidan av mottagen data om aktuella luftföroreningar för städer. Se [getCurrentPollutionByCity()](#api-getCurrentPollutionByCity) för beskrivning av vad pollutionData-parametern innehåller. 

Varje stad presenteras som en ruta med namn och land överst, nuvarande mängder luftföroreningar. Hela rutan kan kollapsas och expanderas genom att klicka på stadsnamnet.

### Exempel
Presentera information om aktuella luftföroreningar i första staden vars namn matchar "Malmö" på webbsidan.

`getCurrentPollutionByCity("Malmö", 1).then(buildCurrentPollutionCallback);`

## <a id="interface-buildPollutionForecastCallback">function buildPollutionForecastCallback(pollutionCities)

Callback-funktion för användning med [getPollutionForecastByCity()](#api-getPollutionForecastByCity), bygger HTML-presentation på webbsidan av mottagen data om 5-dygnsprognoser för luftföroreningar i städer. Se [getPollutionForecastByCity()](#api-getPollutionForecastByCity) för beskrivning av vad pollutionCities-parametern innehåller. 

Varje stad presenteras som en ruta med namn och land överst, följt av prognoser över luftföroreningar grupperade per dag. Hela rutan kan kollapsas och expanderas genom att klicka på stadsnamnet. Listan över prognostillfällen för varje dag kan kollapsas och expanderas genom att klicka på dagens datum.

### Exempel
Presentera information om förutspådda luftföroreningar för nästkommande 5 dagar i städer vars namn matchar "Malmö" på webbsidan.

`getPollutionForecastByCity("Malmö").then(buildPollutionForecastCallback);`

## <a id="interface-showErrorMessage">function showErrorMessage(errorText)

Visa felmeddelande för användaren på webbsidan. Parametern errorText är felmeddelandet som skall visas. 

## <a id="interface-clearErrorMessages">function clearErrorMessages()

Ta bort eventuella felmeddelanden som visas för användaren på webbsidan.

***
 
 
 
 

 

 

### Parameter weatherSearchResult som skickas till callbackfunktionen är en Array med objekt för varje plats/stad med följande properties:

*         location                Objekt med info om platsen vädenprognosen gäller 
*         cityName                Namn på staden
*         countryName             Namn på landet staden ligger i
*         sunrise                 Tid då solen går upp på platsen
*         sunset                  Tid då solen går ner på platsen
    
*         forecasts:              objekt med datum som property som innehåller en array av forecast-objekt med prognoser för den dagen {
*         dateTime:               datum och tid för denna prognos som text
*         date:                   datum för denna prognos som text
*         longDate:               datum i längre format typ "Onsdag 10 januari"
*         time:                   klockslag för denna prognos som text
*         timeHour:               enbart timmen i klockslaget
*         timeOfDay:              Tid på dygnet (Day/Night)
*         cloudinessPercent:      molnighet i procent [0-100]
*         temperature:            temperatur i celsius
*         temperatureFeelsLike:   upplevd temperatur pga blåst i celsius
*         humidityPercent         luftfuktighet i procent [0-100]
*         pressure:               atmosfäriskt lufttryck (hPa)
*         visibilityMeters:       sikt i meter [0-10000]
*         windSpeed:              vindhastighet i meter per sekund
*         windSpeedGust:          vindhastighet i vindbyar i meter per sekund
*         windDirectionDegrees:   vindriktning i grader (Nord = 0, Öst = 90, Syd = 180, Väst 270)
*         rainOrSnowChance:       chans för nederbörd i procent [0-100]
*         snowAmount:             snömängd i mm
*         rainAmount:             regnmängd i mm
*         weatherType:            Objekt: main = vädertyp (t.ex "Clouds"), description = kort beskrivning (t.ex "overcast clouds"), icon = ID för väder-ikon från API utan filändelse och sökväg (t.ex "02n")
                                För betydelse av ID, se https://openweathermap.org/weather-conditions

### pollutionData - array med (stad)objekt som innehåller: 

###     plats 
*         cityName:       Name of city (in English),
*         country:        country code,
*         countryName:    Name of country (in English)
*         state:          Name of state, if applicable (in English)
    
###     qualityIndex : [1, 2, 3, 4, 5] 1 = Good, 2 = Fair, 3 = Moderate, 4 = Poor, 5 = Very Poor
###     föroreningsdata - Array med prognos-objekt som innehåller följande
*         "co":       concentration of CO (Carbon monoxide), μg/m3
*         "no":       concentration of NO (Nitrogen monoxide), μg/m3
*         "no2":      concentration of NO2 (Nitrogen dioxide), μg/m3
*         "o3":       concentration of O3 (Ozone), μg/m3
*         "so2":      concentration of SO2 (Sulphur dioxide), μg/m3
*         "pm2_5":     concentration of PM2.5 (Fine particles matter), μg/m3
*         "pm10":     concentration of PM10 (Coarse particulate matter), μg/m3
*         "nh3":      concentration of NH3 (Ammonia), μg/m3
      
