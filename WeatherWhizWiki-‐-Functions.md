# api.js

## function getWeatherForecastByCity(cityName, maxResults = 5)

Funktion som tar namnet på en stad som parameter och hämtar ut 5-dygnsprognos för väder för alla städer som motsvarar det namnet. Parametern maxResults begränsar max antal städer resultatet får innehålla. 

### Returvärde
Funktionen returnerar ett Promise; dess callback-funktion får en array med objekt som argument, där varje objekt motsvarar en stad och innehåller kort information om platsen samt dess väderprognoser.

### Callback
**Funktionsparameter** - array med objekt med föjande egenskaper:
* **location** -                         objekt med info om platsen vädenprognosen gäller: 
    * **location.cityName** -               namn på staden
    * **location.countryName** -            namn på landet staden ligger i
    * **location.sunrise** -                tid då solen går upp på platsen
    * **location.sunset** -                 tid då solen går ner på platsen

* **forecasts** -                             objekt där varje prognos-datum är en egenskap som innehåller en array av forecast-objekt med prognoser var 3 timme för den dagen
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
    * **forecasts.weatherType** -             Objekt med följande egenskaper: 
        * **forecasts.weatherType.main** -        vädertyp (t.ex "Clouds"), 
        * **forecasts.weatherType.description** - kort beskrivning (t.ex "overcast clouds"), 
        * **forecasts.weatherType.icon** -        ID för väder-ikon från API utan filändelse och sökväg (t.ex "02n")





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
      