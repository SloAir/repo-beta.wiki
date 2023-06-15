The Kotlin Desktop Compose App has two parts:
- web data scraper,
- UI for generating, editing and saving data.

<br></br>
# 1. Installation
The application is not yet packaged so one needs and IDE for running Kotlin (recommendation: IntelliJ IDEA *any* edition).

<br></br>
# 2. Project structure

TODO

<br></br>
# 3. Codebase
Here, we will demonstrate the different functionalities of the source code.

## 3.1 Data scraper
It is implemented with the skrape{it} Kotlin library and custom data models.

### 3.1.1 Data models
"@Serializable" is added to the classes so they can be serialized/deserialized to/from JSON using another Kotlin library.

Example - Arrival class:
```kotlin
@Serializable
class Arrival(
    override var id: Int,
    override var date: String,
    override var planned: String,
    override var expected: String,
    override var destination: String,
    override var flightNumber: String,
    override var flightStatus: String
): Flight()
```

### 3.1.2 Scrapping data
A skrape request using "HttpFetcher" is sent to the provided site:
```kotlin
val scrapedData = skrape(HttpFetcher) {
    request {
        url = "https://www.lju-airport.si/sl/leti/odhodi-in-prihodi/"
    }
    response { ... }
}
```

Inside the response block the HTML that was fetched is processed:

First a string array is created:
```kotlin
val strArray = arrayOf("arrivals", "departures")
```

Then we iterate over this array and scrape the desired data; arrivals and departures. The process for how the data is acquired differs/is custom made for every field:
```kotlin
strArray.forEach { str ->
    findFirst("div.js-tab.${str}") {
        val test = this.children
        val tabDay = test.find { it.hasClass("js-tab-day") && it.hasClass("selected") }
        val tabDayChildren = tabDay?.children
        val tableList = tabDayChildren?.find { it.hasClass("quick-flights-table") }
        val tableListChildren = tableList?.children
        val quickFlightsList = tableListChildren?.find { it.hasClass("quick-flights-table-list") }
        val flights = quickFlightsList?.children
        val flightsDiv = flights?.filter { it.hasClass("quick-flights-item") && it.hasClass("js-search-row") }

        flightsDiv ?: return@findFirst

        flightsDiv.forEach { div ->
            val elements = div.allElements
            val date =
                elements.find { it.hasClass("date") && it.hasClass("f-hide-on-mobile") }?.text
                                        ?: "empty"
            val planned =
                elements.find { it.hasClass("planned") }?.text?.split(" ")?.get(0) ?: "empty"
            val expected = elements.find { it.hasClass("expected") }?.text?.trim()
                ?.takeUnless { it.isBlank() } ?: "empty"
            var flightNumber = "empty"
            val destination = elements.find { it.hasClass("destination") }?.let { destElement ->
                flightNumber = destElement.findFirst("span.flight-num").text
                destElement.text.replace(flightNumber, "").trim()
            } ?: "empty"
            val exit =
                elements.find { it.hasClass("exit") && it.hasClass("f-hide-on-mobile") }?.text ?: "empty"
            val check =
                elements.find { it.hasClass("checkin") && it.hasClass("f-hide-on-mobile") }?.text ?: "empty"
            val status = elements.find { it.hasClass("status") }?.let {
                val text = it.text.trim()
                    text.ifBlank { "empty" }
            } ?: "empty"
    ...
```

The fetched data is then added to a list based on their respective type:
```kotlin
if(str == "departures") {
    departureData.add(
        Departure(
            id = IdGenerator.setId(),
            date = date,
            planned = planned,
            expected = expected,
            destination = destination,
            flightNumber = flightNumber,
            exitTag = exit,
            checkIn = check,
            flightStatus = status
        ) 
    )
}
else {
    arrivalsData.add(
        Arrival(
            id = IdGenerator.setId(),
            date = date,
            planned = planned,
            expected = expected,
            destination = destination,
            flightNumber = flightNumber,
            flightStatus = status
        )
    )
}
```

Serialize the data for DB insertion:
```kotlin
fun serialize(
    flights: SnapshotStateList<Flight>,
    date: String
): String {
    val list: MutableList<Flight> = mutableListOf()

    flights.forEach { flight ->
        list.add(flight)
    }

    val jsonObject = JsonObject(date, list)

    return Json.encodeToString(jsonObject)
}
```



