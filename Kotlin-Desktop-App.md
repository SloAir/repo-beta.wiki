Implementation of a desktop application in Kotlin, that:
- scrapes the data from a website and sends it to the API,
- generates dummy data for insertion into the database (for simulation purposes),
- implements an UI for generating, editing and saving data.

It features a simple GUI for the user to interact with the data. Fetched and generated data can be edited or deleted.

<br></br>
# 1. Installation
The application is not yet packaged so one needs and IDE for running Kotlin (recommendation: IntelliJ IDEA *any* edition).

<br></br>
# 2. Project structure
Codebase has two main directories:
- root directory,
- Kotlin source code directory.

## 2.1 Root directory
This part of the project folder structure contains the following files:
- build.gradle.kts:
     - this file contains all of the dependencies needed for the application to run on,
- .gitignore,
- .env file:
     - contains some of the sensitive data about the server URL,
- and some of the Gradle generated files.

## 2.2 Source code
This directory contains all of the source code files, which are broken down into several components:
- data folder:
     - this directory contains **scraper** data models, and some helper files,
- generator folder:
     - this directory contains **generator** logic, algorithms and data models for the generator
- view folder:
     - this directory contains **Composable** functions, which display and handle user interaction with the application.

<br></br>
# 3. Codebase
This chapter will show and demonstrate how the application is implemented and how it works.

## 3.1 Scraper
In here, the data classes are implemented for objects to encapsulate all of the data fetched from the website. We implemented the initial parent class, that is JSON serializable.

### 3.1.1 Flight.kt
```kotlin
// superclass needs to be sealed and has to have variables defined as abstract
// in order to serialize the subclasses
// source: https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/polymorphism.md#sealed-classes
@Serializable
sealed class Flight {
    abstract var id: Int
    abstract var date: String
    abstract var planned: String
    abstract var expected: String
    abstract var destination: String
    abstract var flightNumber: String
    abstract var flightStatus: String
}
```

From this class, the following '*Arrival*' and '*Departure*' classes inherit the properties for further abstraction.

### 3.1.2 Arrival.kt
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

### 3.1.3 Departure.kt
```kotlin
@Serializable
class Departure(
    override var id: Int,
    override var date: String,
    override var planned: String,
    override var expected: String,
    override var destination: String,
    override var flightNumber: String,
    var exitTag: String,
    var checkIn: String,
    override var flightStatus: String
): Flight()
```

### 3.1.4 IdGenerator.kt
This singleton was created as a helper function, so each of the objects would have a unique ID, used for mapping in the **views** files, when manipulating the data.

```kotlin
object IdGenerator {
    var id: Int = 0

    fun setId(): Int { return id++ }
}
```

Object has an 'id' property, which is incremented every time we use the '**setId()**' function, in which it stores the latest value that was set to some object.

### 3.1.5 DateParser.kt
This object was implemented, so we could store a date as a key in the database, and so that we could sort the dates accordingly. Scraper fetches date from a website in a format of '**DD. MMM.**, where 'DD' is an integer value, and 'MMM' is a string, which contains a abbreviation of the current month.

```kotlin
object DateParser {
    private fun parseDay(day: String): String {
        var str = day

        if(day.length == 1) {
            str = "0$day"
        }

        return str
    }

    private fun parseMonth(month: String): String {
        return when(month) {
            "jan" -> "01"
            "feb" -> "02"
            "mar" -> "03"
            "apr" -> "04"
            "maj" -> "05"
            "jun" -> "06"
            "jul" -> "07"
            "avg" -> "08"
            "sep" -> "09"
            "okt" -> "10"
            "nov" -> "11"
            "dec" -> "12"
            else -> "NA"
        }
    }

    // format example: '13. jun.'
    // function returns date as a string in format YYYY/MM/DD
    fun parseDate(date: String): String {
        val splitDate = date.split('.')
        val dateList = mutableListOf<String>()

        splitDate.forEachIndexed { index, item ->
            dateList.add(item.replace(" ", ""))
        }

        val day = parseDay(dateList[0])
        val month = parseMonth(dateList[1])
        val year = LocalDate.now().year

        return("$year/$month/$day")
    }
}
```

### 3.1.6 Request.kt
This object's job is to send a request to the API, in which it sends the serialized JSON data to an API endpoint, which handles the insertion/update of the JSON, according to the date of all of the flights, and returns the server's response. 
```kotlin
object Request {
    data class Response(
        val statusCode: Int,
        val headers: Map<String, List<String>>? = null,
        val body: String? = null
    )

    fun sendRequest(
        url: String,
        method: String = "GET",
        headers: Map<String, String>? = null,
        body: String? = null
    ): Response
    {
        val conn = URL(url).openConnection() as HttpURLConnection

        with(conn) {
            requestMethod = method
            doOutput = body != null
            headers?.forEach(this::setRequestProperty)
        }

        if(body != null) {
            conn.outputStream.use {
                it.write(body.toByteArray())
            }
        }

        val responseBody = conn.inputStream.use { it.readBytes() }.toString(Charsets.UTF_8)

        return Response(conn.responseCode, conn.headerFields, responseBody)
    }
}
```

### 3.1.7 Scraper
This file contains a function, that scrapes the data from the website, and a function that serializes the fetched data into a JSON array/string.
```kotlin
@Serializable
data class JsonObject(
    val date: String,
    val schedule: List<Flight>
)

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

When the application is opened, the scraper fetches the data and then creates the objects, which are stored in the entrypoint of the application, which can be then sent to the API for further data manipulation.

## 3.2 Generator
This part of the code generates dummy data for the insertion into the database. We implemented a *Generator* object, that contains four different generator objects, according to the data type:
- aircraft,
- airline,
- airport,
- flight.

Each of these objects inherit from an **IGenerator** interface.

We also have data models for the objects, which encapsulate the data we want to generate for each object. We generate the dummy data from .txt files, which are included in the subfolders of each class' main folder and contain made-up strings (airport names, aircraft model, etc.).

Here is an example of a **Flight** data class and it's subclasses:
```kotlin
@Serializable
data class FlightIdentification(
    var id: String,
    var callsign: String
)

@Serializable
data class FlightStatus(var live: String)

@Serializable
data class TimeData(
    var departure: Long?,
    var arrival: Long?
)

@Serializable
data class TimeOther(
    var eta: Long,
    var updated: Long
)

@Serializable
data class TimeHistorical(
    // has to be spelled 'flighttime' and not 'flightTime' because of API
    var flighttime: String,
    var delay: String
)

@Serializable
data class FlightTime(
    var scheduled: TimeData,
    var real: TimeData,
    var estimated: TimeData,
    var other: TimeOther,
    var historical: TimeHistorical
)

@Serializable
data class FlightTrail(
    var lat: Float,
    var lng: Float,
    var alt: Int,
    var spd: Int,
    var ts: Long,
    var hd: Int
)

@Serializable
data class Flight(
    val id: Int,
    var identification: FlightIdentification,
    var status: FlightStatus,
    var owner: Airline,
    var airspace: String? = null,
    var time: FlightTime,
    var trail: List<FlightTrail>,
    var firstTimestamp: Long
)
```

These classes are serializable and encapsulate all of the needed data. In this example, all of the classes are used in the main **Flight** class as class properties. 

### 3.2.1 IGenerator
This interface serves as a template for generator objects, that *need* to implement interface's methods.
```kotlin
interface IGenerator<T> {
    fun generateOne(): T
    fun generate(len: Int): SnapshotStateList<T>
    fun serialize(arr: List<T>): String
}
```

Examples of implemented interface functions in child classes: 
This function generates one Airport object:
```kotlin
override fun generateOne(): Airport {
     val airportName = generateAirportName()

     return Airport(
          id = IdGenerator.setId(),
          name = airportName,
          code = generateAirportCode(),
          position = generateAirportPosition(),
          isVisible = true,
          website = generateRandomWebsite(airportName)
     )
}
```

This function generates an entire array of Flight objects:
```kotlin
override fun generate(len: Int): SnapshotStateList<Flight> {
     val flights = SnapshotStateList<Flight>()


     for(i in 0 until len) {
          val trailLen = Random.nextInt(10, 100)

          flights.add(
               Flight(
                    id = IdGenerator.setId(),
                    identification = generateFlightIdentification(),
                    status = generateStatus(),
                    owner = generateAirline(),
                    airspace = null,
                    time = generateTime(),
                    trail = generateFlightTrail(trailLen),
                    firstTimestamp = Instant.now().epochSecond
               )
          )
     }

     return flights
}
```

This function serializes the whole array of Flight objects:
```kotlin
override fun serialize(arr: List<Flight>): String {
     return Json.encodeToString(ListSerializer(Flight.serializer()), arr)
}
```

### 3.2.2 Generator
This object contains all of the four data generators, and a variable, which stores current working directory, so we can call the .txt files for generation purposes:
```kotlin
private val currentDirectory = System.getProperty("user.dir") + "/src/jvmMain/kotlin/generator"
```

#### 3.2.2.1 Aircraft Generator
This singleton contains inherited functions from the interface, and some algorithms for random data generation. We will demonstrate some examples of algorithms.

This function generates a random registration number:
```kotlin
private fun generateRandomRegistrationNumber(): String {
     val randomPos = Random.nextInt(0, 1000)

     val letters = listOf('A' .. 'Z')
     var registrationNumber = ""

     when(randomPos % 2) {
          0 -> {
               registrationNumber += letters.flatten().random()
               registrationNumber += "-"
               for(i in 0 until 4) {
                    registrationNumber += letters.flatten().random()
               }
          }
          1 -> {
               for(i in 0 until 2) {
                    registrationNumber += letters.flatten().random()
               }
               registrationNumber += "-"
               for(i in 0 until 3) {
                    registrationNumber += letters.flatten().random()
               }
          }
     }

     return registrationNumber
}
```

This function generates a random array of aircraft images, which can then be displayed on the React app:
```kotlin
private fun generateAircraftImages(len: Int): List<AircraftImage> {
     val aircraftImages: MutableList<AircraftImage> = mutableListOf()

     val imageSrc = readFromFile("$currentDirectory/model/aircraft/data/images/src.txt")
     val imageLink = readFromFile("$currentDirectory/model/aircraft/data/images/link.txt")
     val imageCopyright = readFromFile("$currentDirectory/model/aircraft/data/images/copyright.txt")
     val imageSource = readFromFile("$currentDirectory/model/aircraft/data/images/source.txt")

     val generatedNumbers: MutableList<Int> = mutableListOf()

     for(i in 0 until len) {
          val random = Random.nextInt(0, imageSrc.size)

          if(generatedNumbers.contains(random)) {
               continue
          }

          val src = imageSrc[random]
          val link = imageLink[random]
          val copyright = imageCopyright[random]
          val source = imageSource[random]

          generatedNumbers.add(random)

          aircraftImages.add(
               AircraftImage(
                    src = src,
                    link = link,
                    copyright = copyright,
                    source = source
               )
          )
     }

     return aircraftImages
}
```

#### 3.2.2.2 Airline Generator
This object contains algorithms for randomization of Airline object's properties. We will demonstrate some examples of algorithms.

This function generates a random airline name:
```kotlin
private fun generateAirlineName(): String {
     var name = ""

     val airlinesList = readFromFile("$currentDirectory/model/airline/data/airlines.txt")
     val adjectiveList = listOf(
          "Airways",
          "Airlines",
          "Air",
          "Fly"
     )

     val randomAirline = Random.nextInt(0, airlinesList.size)
     val randomAdjective = Random.nextInt(0, adjectiveList.size)

     val airline = airlinesList[randomAirline]

     when(val adjective = adjectiveList[randomAdjective]) {
          "Airways", "Airlines" -> name = "$airline $adjective"
          "Air" -> {
               val random = Random.nextInt(0, 1000)
               when(random % 3) {
                    0 -> name = "$adjective $airline"
                    1 -> name = "$adjective$airline"
                    2 -> name = "$airline$adjective"
               }
          }
          "Fly" -> name = "$adjective$airline"
     }

     return name
}
```

### 3.2.2.3 Airport Generator
This object contains algorithms for randomization of Airport object's properties. We will demonstrate some examples of algorithms.

This function generates the airport's random position on the Globe:
```kotlin
private fun generateAirportPosition(
     minLat: Int,
     maxLat: Int,
     minLng: Int,
     maxLng: Int,
     minAlt: Int,
     maxAlt: Int
): AirportPostion {
     val divisor = 1_000_000

     val latitude = (Random.nextInt(minLat .. maxLat).toFloat() / divisor)
     val longitude = (Random.nextInt(minLng .. maxLng).toFloat() / divisor)
     val altitude = Random.nextInt(minAlt, maxAlt)

     return AirportPostion(
          latitude = latitude,
          longitude = longitude,
          altitude = altitude,
          country = generateRandomCountry(),
          region = generateRandomRegion()
     )
}
```

### 3.2.2.4 Flight Generator 
This object contains algorithms for randomization of Flight object's properties. We will demonstrate some examples of algorithms.

This function randomly generates flight's identification field:
```kotlin
private fun generateFlightIdentification(): FlightIdentification {
     var id = ""
     val idLen = 8
     val idCharacters = listOf('0' .. '9', 'a' .. 'z')

     for(i in 0 until idLen) {
          id += idCharacters.flatten().random()
     }

     var callsign = ""
     val callsignLen = 6
     val callsignCharacters = listOf('0' .. '9', 'A' .. 'Z')

     for(i in 0 until callsignLen) {
          callsign += callsignCharacters.flatten().random()
     }

     return FlightIdentification(
          id = id,
          callsign = callsign
     )
}
```

### 3.2.3 UI implementation
This part of the codebase implements the UI for the user to interact with the fetched and generated data. The data can be modified or deleted before sending it to the API endpoints.

The root directory of the *View* part of the application contains an entrypoint into the application and a '*components*' directory, which contains:
- separate views for the '**Parser**' and '**Generator**' view,
- encapsulated objects that contain data about navgiation routing,
- navigation bar implementation.

#### 3.2.3.1 Entrypoint
