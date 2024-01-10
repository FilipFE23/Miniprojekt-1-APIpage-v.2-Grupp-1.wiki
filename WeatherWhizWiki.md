# Grupp 1 - WeatherWhizWiki

WeatherWhiz är en app som ger dig möjligheten att söka fram meteorologisk data från geografiska träffpunkter genom sökning på stad eller kommun. Datan hämtas från openweathermap.org-API't. Du kan få fram temperatur, vind, nederbörd och förorenings uppgifter. 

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
    

