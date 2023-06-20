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

### 3.2.2 Generator object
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

#### 3.2.2.3 Airport Generator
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

#### 3.2.2.4 Flight Generator 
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

## 3.3 UI implementation
This part of the codebase implements the UI for the user to interact with the fetched and generated data. The data can be modified or deleted before sending it to the API endpoints.

The root directory of the *View* part of the application contains an entrypoint into the application and a '*components*' directory, which contains:
- separate views for the '**Parser**' and '**Generator**' view,
- encapsulated objects that contain data about navgiation routing,
- navigation bar implementation.

### 3.3.1 Entrypoint
This file serves as an entry to the application. It contains *navigation bar* display function and state memory, and a **main** function, which executes the startup of the application.

Navigation bar implementation:
```kotlin
// function displays a bottom navigation bar menu
// for parser and generator part of the app
@Composable
fun NavigationBar(
    elements: List<TopNavigation>,
    currentRoute: String,
    clickedRoute: (String) -> Unit
) {
    val height = 50.dp

    TopNavigation(
        modifier = Modifier
            .height(height)
    ) {
        elements.forEach { item ->
            val interactionSource = remember { MutableInteractionSource() }
            val isHovered by interactionSource.collectIsHoveredAsState()

            Button(
                onClick = { clickedRoute(item.route) },
                shape = RectangleShape,
                modifier = Modifier
                    .hoverable(interactionSource = interactionSource)
                    .weight(1f)
                    .fillMaxSize(),
                elevation = ButtonDefaults.elevation(0.dp, 0.dp, 0.dp, 0.dp, 0.dp),
                colors = ButtonDefaults.buttonColors(
                    backgroundColor = if(isHovered) Color(COLOR_BACKGROUND) else Color(COLOR_BUTTON),
                    contentColor = Color(COLOR_PRIMARY)
                )
            ) {
                Icon(
                    imageVector = item.icon,
                    contentDescription = null,
                    modifier = Modifier
                        .size(28.dp)
                )
                Spacer(
                    modifier = Modifier
                        .width(16.dp)
                )
                Text(
                    text = item.title,
                    fontFamily = FontFamily.Monospace,
                    fontWeight = FontWeight.ExtraLight,
                    fontSize = 24.sp,
                )
            }
        }
    }
}
```
This function displays the main navigation bar on the top of the screen.

Main screen logic:
```kotlin
@Composable
fun MainScreen() {
    var currentRoute by remember { mutableStateOf(DEFAULT_NAVIGATION_ROUTE) }
    val (parserRoute, generatorRoute) = TopNavigation.getAllRoutes()

    val arrivals = remember { mutableStateOf(scrapeData().first) }
    val departures = remember { mutableStateOf(scrapeData().second) }

    Scaffold(
        topBar = {
            NavigationBar(
                elements = TopNavigation.getAllElements(),
                currentRoute = DEFAULT_NAVIGATION_ROUTE,
                clickedRoute = { route ->
                    currentRoute = route
                }
            )
        },
        backgroundColor = Color(COLOR_BACKGROUND)
    ) {
        when(currentRoute) {
            parserRoute ->
                ParserView.ParserScreen(
                    arrivals = arrivals.value,
                    departures = departures.value,
                )
            generatorRoute ->
                GeneratorView.GeneratorScreen()
        }
    }
}
```

When we click on an element of a top, the program remembers it's current route and it displays content according to that selected route.

And finally, the entrypoint into the application:
```kotlin
fun main() = application {

    val windowState = rememberWindowState(
        width = 1900.dp,
        height = 1000.dp
    )

    Window(
        onCloseRequest = ::exitApplication,
        title = "Data parser",
        state = windowState
    ) {
        MainScreen()
    }
}
```

From here, we can access every subview of the application, by using the bottom navigation bar, which remembers the current accessed tab of the application.

The navigation bar has implemented objects that inherit from the **BottomNavigationBar** class and contain data about:
- routes,
- titles,
- icons.

```kotlin
open class TopNavigation(
    val route: String,
    val title: String,
    val icon: ImageVector
) {
    object Parser: TopNavigation(
        route = "parser",
        title = "PARSER",
        icon = Icons.Rounded.Create
    )

    object Generator: TopNavigation(
        route = "generator",
        title = "GENERATOR",
        icon = Icons.Rounded.Build
    )

    companion object {
        fun getAllElements(): List<TopNavigation> {
            return listOf(
                Parser,
                Generator
            )
        }

        fun getAllRoutes(): List<String> {
            return listOf(
                Parser.route,
                Generator.route
            )
        }
    }
}
```

This is implemented because of the easier organization and clearer code.

### 3.3.2 Parser UI
Here, we have implemented a part of the application, which fetches data from a website using *skraper.it* Kotlin library. 

The display implements a separate navigation bar under the main navigation bar, so we can access the arrivals and departures separately. Like before, we encapsulated the navigation bar data (routes, icons, titles) inside of a Kotlin object:
```kotlin
open class ParserNavigation(
    val route: String,
    val title: String,
    val icon: ImageVector
) {
    object Arrivals: ParserNavigation(
        route = "arrivals",
        title = "ARRIVALS",
        icon = Icons.Rounded.Add
    )

    object Departures: ParserNavigation(
        route = "departures",
        title = "DEPARTURES",
        icon = Icons.Rounded.Refresh
    )

    companion object {
        fun getAllElements(): List<ParserNavigation> {
            return listOf(
                Arrivals,
                Departures
            )
        }

        fun getAllRoutes(): List<String> {
            return listOf(
                Arrivals.route,
                Departures.route
            )
        }
    }
}
```

This helps for easier organization, clearer code and future modification of the codebase. 

The UI features different components, which display the data and allow the manipulation of the data. They are broken down into smaller components for recyclication of the code, so the functions don't duplicate.

Function that renders all of the object's properties:
```kotlin
@Composable
fun RenderData(
     flight: Flight,
     isEditing: Boolean
) {
     Row(
          verticalAlignment = Alignment.CenterVertically,
          modifier = Modifier
               .padding(10.dp)
     ) {
          CardText(
               text = flight.date,
               weight = 0.33f,
               label = "Date",
               isEditing = isEditing,
               onTextChange = {
               flight.date = it
               }
          )
          CardText(
               text = flight.expected,
               weight = 0.33f,
               label = "Expected",
               isEditing = isEditing,
               onTextChange = {
               flight.expected = it
               }
          )
          CardText(
               text = flight.planned,
               weight = 0.33f,
               label = "Planned",
               isEditing = isEditing,
               onTextChange = {
               flight.planned = it
               }
          )
     }
}
```

This is a snippet of the code that uses some of the created components that can be reused for rendering the data as a row. Each object is displayed as a card in a *LazyColumn*.

This is how the object's card will render:
```kotlin
@Composable
fun FlightCard(flight: Flight, onDelete: (Flight) -> Unit) {
     var isEditing by remember { mutableStateOf(false) }

     Row(
          verticalAlignment = Alignment.CenterVertically,
          modifier = Modifier
               .padding(10.dp)
               .border(
               width = 1.dp,
               color = Color(COLOR_PRIMARY),
               shape = RoundedCornerShape(5.dp)
               )
               .background(color = Color(COLOR_CARD))
               .fillMaxWidth(0.85f)
     ) {
          Icon(
               imageVector = Icons.Rounded.List,
               contentDescription = null,
               modifier = Modifier
               .size(128.dp)
               .weight(0.15f)
          )
          Column(
               modifier = Modifier
               .weight(0.6f)
          ) {
               RenderData(
               flight = flight,
               isEditing = isEditing
               )
          }
          Row(
               horizontalArrangement = Arrangement.Center,
               modifier = Modifier
               .weight(0.25f)
          ) {
               EditButton(onClick = { isEditing = !isEditing })
               DeleteButton(onClick = { onDelete(flight) })
          }
     }
}
```

The card supports editing and deletion of that same object. 

On edit, the function will call a callback function, which changes the state of the card and allows for text manipulation. It will then refresh the card, according to the changed text (implementation described later).

On delete, the function calls a callback function, that deletes the object from an array of flights (arrivals or departures) and deletes a card in the application. It then updates the column, so that the card does not render anymore (implementation described later).

Rendering the flights:
```kotlin
Column(
     horizontalAlignment = Alignment.CenterHorizontally,
     verticalArrangement = Arrangement.Center,
     modifier = Modifier
          .fillMaxWidth()
)  {
     Box(
          modifier = Modifier
          .weight(1f)
          .fillMaxWidth()
     ) {
          LazyColumn(
          horizontalAlignment = Alignment.CenterHorizontally,
          verticalArrangement = Arrangement.Center,
          modifier = Modifier
               .fillMaxWidth()
          ) {
               items(flights, key = { flight -> flight.id }) { flight ->
                    FlightCard(flight, onDelete = {
                         flights.remove(flight)
                    })
               }
          }
     }
}
```
This part of the code renders each flight as a card and displays them on the screen. It maps each flight to a different index with an unique key, which then supports the deletion of a selected flight.

If we then click the **SEND** button, the data is sent to the API endpoint, according to it's data type:
```kotlin
SendButton(
     onClick = {
     val date = DateParser.parseDate(flights[0].date)
     val json = serialize(flights, date)
     if(checkFlightType<Arrival>(flights)) {
          Request.sendRequest(
               url = "http://$SERVER_URL:$SERVER_PORT/api/arrivals/post/",
               method = "POST",
               headers = mapOf(
                    "Content-Type" to "application/json"
               ),
               body = json
          )
     }
     else if(checkFlightType<Departure>(flights)) {
          Request.sendRequest(
               url = "http://$SERVER_URL:$SERVER_PORT/api/departures/post/",
               method = "POST",
               headers = mapOf(
                    "Content-Type" to "application/json"
               ),
               body = json
          )
     }
     flights.clear()
     }
)
```

Navigation implementation is pretty much the same as on the main screen, but it is only accessable in the 'Parser' view of the application:
```kotlin
@Composable
fun ParserNavigation(
     elements: List<ParserNavigation>,
     currentRoute: String,
     clickedRoute: (String) -> Unit
) {
     LazyRow(
          horizontalArrangement = Arrangement.SpaceEvenly,
          modifier = Modifier
               .padding(8.dp)
               .drawBehind {
               // https://medium.com/@banmarkovic/jetpack-compose-bottom-border-8f1662c2aa84
               drawLine(
                    color = Color(COLOR_PRIMARY),
                    start = Offset(0f, size.height),
                    end = Offset(size.width, size.height),
                    strokeWidth = 1.dp.toPx()
               )
               }
               .fillMaxWidth()
     ) {
          items(elements) { item ->
               Button(
               onClick = { clickedRoute(item.route) },
               colors = ButtonDefaults.buttonColors(
                    backgroundColor = Color.Transparent
               ),
               contentPadding = PaddingValues(0.dp),
               elevation = ButtonDefaults.elevation(0.dp, 0.dp, 0.dp, 0.dp, 0.dp)
               ) {
               Text(
                    text = item.title,
                    fontFamily = FontFamily.Monospace,
                    fontWeight = FontWeight.ExtraLight,
                    fontSize = 20.sp,
                    color = Color(COLOR_PRIMARY)
               )
               }
          }
     }
}
```

The entrypoint to the 'Parser' part of the application as well remembers the current selected route that we are accessing. It gets the lists of the arrivals and departures as arguments, so that the application does not need to get the data every time we change the view (Parser, Generator), and it is saved in the main entrypoint of the program:
```kotlin
@Composable
fun ParserScreen(
     arrivals: SnapshotStateList<Flight>,
     departures: SnapshotStateList<Flight>
) {
     var currentRoute by remember { mutableStateOf(DEFAULT_PARSER_ROUTE) }
     val (arrivalsRoute, departuresRoute) = ParserNavigation.getAllRoutes()

     Column {
          ParserNavigation(
               elements = ParserNavigation.getAllElements(),
               currentRoute = DEFAULT_PARSER_ROUTE,
               clickedRoute = { route ->
               currentRoute = route
               }
          )
          when(currentRoute) {
               arrivalsRoute -> RenderFlights(arrivals)
               departuresRoute -> RenderFlights(departures)
          }
     }

     println(SERVER_URL)
}
```

### 3.3.3 Generator UI
The Generator UI is a bit more complex than the Parser's UI, due to having different routes inside of the view.

It also uses the subnavigation bar, just for this view. The data is saved inside of a **GeneratorNavigation** object:
```kotlin
open class GeneratorNavigation(
    val route: String,
    val title: String,
    val icon: ImageVector
)  {
    object Aircrafts: GeneratorNavigation(
        route = "aircrafts",
        title = "Aircrafts",
        icon = Icons.Rounded.Add
    )

    object Airlines: GeneratorNavigation(
        route = "airlines",
        title = "Airlines",
        icon = Icons.Rounded.Add
    )

    object Airports: GeneratorNavigation(
        route = "airports",
        title = "Airports",
        icon = Icons.Rounded.Add
    )

    object Flights: GeneratorNavigation(
        route = "flights",
        title = "Flights",
        icon = Icons.Rounded.Add
    )

    companion object {
        fun getAllElements(): List<GeneratorNavigation> {
            return listOf(
                Aircrafts,
                Airlines,
                Airports,
                Flights
            )
        }

        fun getAllRoutes(): List<String> {
            return listOf(
                Aircrafts.route,
                Airlines.route,
                Airports.route,
                Flights.route
            )
        }
    }
}
```

Since there are a lot of functions that generate different objects, we will show an example of a '*GenerateAircrafts*' function:
```kotlin
fun GenerateAircrafts(onGenerateAircrafts: (Int, Int, Int, Int) -> Unit) {
     var size by remember { mutableStateOf("0") }
     var imagesSize by remember { mutableStateOf("0") }
     var flightHistoryMin by remember { mutableStateOf("0") }
     var flightHistoryMax by remember { mutableStateOf("0") }

     Column(
          horizontalAlignment = Alignment.CenterHorizontally,
          verticalArrangement = Arrangement.Top,
          modifier = Modifier
               .fillMaxWidth()
     ) {
          /* Implementation */
     }
}
```

This function renders the input fields, in which we can type the parameters of the generated data into, as rows in a column.
```kotlin
Row {
     InputAmountInt(
          onChange = { value ->
               size = value
          },
          label = "Aircrafts"
          )
          Spacer(
          modifier = Modifier
               .width(16.dp)
          )
          InputAmountInt(
          onChange = { value ->
               imagesSize = value
          },
          label = "Number of images"
     )
}
```
It uses a component '*InputAmountInt*', which calls a callback function, that remembers the input of the text field and passes the fields as arguments for the generation, when the 'Generate' button is clicked:
```kotlin
GenerateButton(
     onClick = {
          onGenerateAircrafts(
               size.toInt(),
               imagesSize.toInt(),
               flightHistoryMin.toInt(),
               flightHistoryMax.toInt()
          )
     }
)
``` 

When clicked, the onGenerateAircrafts function is being passed to another function, that then calls the 'generate' function from the Generator and generates a list of objects with dummy data.

The generated data is then displayed the same as in the previous chapter: as a card. Cards are then displayed in a column, where user can modify each card (edit/delete).
```kotlin
@Composable
fun RenderAirportData(
     airport: Airport,
     isEditing: Boolean
) {
     Row(
          verticalAlignment = Alignment.CenterVertically,
          modifier = Modifier
               .padding(10.dp)
     ) {
          /* implementation */
     }
     Row(
          verticalAlignment = Alignment.CenterVertically,
          modifier = Modifier
               .padding(10.dp)
     ) {
          /* implementation */
     }
     Row(
          verticalAlignment = Alignment.CenterVertically,
          modifier = Modifier
               .padding(10.dp)
     ) {
          /* implementation */
     }
     Row(
          verticalAlignment = Alignment.CenterVertically,
          modifier = Modifier
               .padding(10.dp)
     ) {
          /* implementation */
     }
}
```

Airport data is rendered as four rows inside of the card. Each row contains 'CardText' components, that then display the data and allow the modification of the data:
```kotlin
CardText(
     text = airport.name,
     weight = 0.33f,
     label = "Name",
     isEditing = isEditing,
     onTextChange = {
          airport.name = it
     }
)
CardText(
     text = airport.code.iata,
     weight = 0.33f,
     label = "IATA",
     isEditing = isEditing,
     onTextChange = {
          airport.code.iata = it
     }
)
CardText(
     text = airport.code.icao,
     weight = 0.33f,
     label = "ICAO",
     isEditing = isEditing,
     onTextChange = {
          airport.code.iata = it
     }
)
```

Cards are then rendered like this:
```kotlin
@Composable
fun AirlineCard(
airline: Airline,
onDelete: (Airline) -> Unit
) {
var isEditing by remember { mutableStateOf(false) }

Row(
     verticalAlignment = Alignment.CenterVertically,
     modifier = Modifier
          .padding(10.dp)
          .border(
               width = 1.dp,
               color = Color(COLOR_PRIMARY),
               shape = RoundedCornerShape(5.dp)
               )
          .background(color = Color(COLOR_CARD))
          .fillMaxWidth(0.85f)
) {
     Icon(
          imageVector = Icons.Rounded.List,
          contentDescription = null,
          modifier = Modifier
               .size(128.dp)
               .weight(0.15f)
     )
     Column(
          modifier = Modifier
          .weight(0.6f)
     ) {
          RenderAirlineData(
               airline = airline,
               isEditing = isEditing
          )
     }
     Row(
          horizontalArrangement = Arrangement.Center,
          modifier = Modifier
               .weight(0.25f)
     ) {
          EditButton(onClick = { isEditing = !isEditing })
          DeleteButton(onClick = { onDelete(airline) })
     }
}
}
```

Rendering sequence inside of a row:
1. generic icon,
2. airline data (editable text fields, etc.),
3. buttons (edit/delete)

When we render the cards, we first have to generate the objects, when user clicks on the 'Generate' button:
```kotlin
@Composable
fun RenderFlights() {
     var flights: SnapshotStateList<Flight> = remember { mutableStateListOf() }

     GenerateFlights(
          onGenerate = { size ->
               flights.clear()
               flights.addAll(Generator.FlightGenerator.generate(size))
          }
     )

     Column(
          horizontalAlignment = Alignment.CenterHorizontally,
          verticalArrangement = Arrangement.Center,
          modifier = Modifier
               .fillMaxWidth()
     ) {
          /* implementation */
     }
}
```

Those cards are then rendered inside of a column:
```kotlin
Column(
     horizontalAlignment = Alignment.CenterHorizontally,
     verticalArrangement = Arrangement.Center,
     modifier = Modifier
          .fillMaxWidth()
) {
     Box(
          modifier = Modifier
               .weight(1f)
               .fillMaxWidth()
     ) {
          LazyColumn(
          horizontalAlignment = Alignment.CenterHorizontally,
          verticalArrangement = Arrangement.Center,
          modifier = Modifier
               .fillMaxWidth()
          ) {
               items(flights, key = { flight -> flight.id }) { flight ->
                    FlightCard(flight, onDelete = {
                         flights.remove(flight)
                    })
               }
          }
     }
}
```

If the list is not empty (if we have generated the objects already), then the 'Send' button generates on the screen, and when clicked, it sends the generated data to an API endpoint, that handles the according objects, using the 'Request' object, described earlier:
```kotlin
if(!flights.isEmpty()) {
     SendButton(
          onClick = {
               val json = Generator.FlightGenerator.serialize(flights)
               Request.sendRequest(
                    url = "http://$SERVER_URL:$SERVER_PORT/api/scraper/flight/post/",
                    method = "POST",
                    headers = mapOf(
                         "Content-Type" to "application/json"
                    ),
                    body = json
               )
               flights.clear()
          }
     )
}
```

The file also contains a navigation bar, that is pretty much the same as Parser's navigation (remembers the current route and displays all of the available routes):
```kotlin
@Composable
fun GeneratorNavigation(
     elements: List<GeneratorNavigation>,
     currentRoute: String,
     clickedRoute: (String) -> Unit
) {
     LazyRow(
          horizontalArrangement = Arrangement.SpaceEvenly,
          modifier = Modifier
               .padding(8.dp)
               .drawBehind {
               // https://medium.com/@banmarkovic/jetpack-compose-bottom-border-8f1662c2aa84
               drawLine(
                    color = Color(COLOR_PRIMARY),
                    start = Offset(0f, size.height),
                    end = Offset(size.width, size.height),
                    strokeWidth = 1.dp.toPx()
               )
               }
               .fillMaxWidth()
     ) {
          items(elements) { item ->
               Button(
               onClick = { clickedRoute(item.route) },
               colors = ButtonDefaults.buttonColors(
                    backgroundColor = Color.Transparent
               ),
               contentPadding = PaddingValues(0.dp),
               elevation = ButtonDefaults.elevation(0.dp, 0.dp, 0.dp, 0.dp, 0.dp)
               ) {
               Text(
                    text = item.title,
                    fontFamily = FontFamily.Monospace,
                    fontWeight = FontWeight.ExtraLight,
                    fontSize = 20.sp,
                    color = Color(COLOR_PRIMARY)
               )
               }
          }
     }
}
```

The main screen of the Generator window is as well fundamentally the same as the Parser's main screen:
```kotlin
@Composable
fun GeneratorScreen(
) {
     var currentRoute by remember { mutableStateOf(DEFAULT_GENERATOR_ROUTE) }
     val (
          aircraftsRoute,
          airlinesRoute,
          airportsRoute,
          flightsRoute
     ) = GeneratorNavigation.getAllRoutes()

     Column {
          GeneratorNavigation(
               elements = GeneratorNavigation.getAllElements(),
               currentRoute = DEFAULT_GENERATOR_ROUTE,
               clickedRoute = { route ->
               currentRoute = route
               }
          )
          when(currentRoute) {
               aircraftsRoute -> RenderAircrafts()
               airlinesRoute -> RenderAirlines()
               airportsRoute -> RenderAirports()
               flightsRoute -> RenderFlights()
          }
     }
}
```

### 3.3.4 Components
For recyclation of the code, we implemented some reusable Composable functions, that can be called across all of the classes, that display data.

Text fields:

- Generic text:
```kotlin
@Composable
fun GenericText(text: String) {
     Text(
          text = text,
          fontFamily = FontFamily.Monospace,
          fontWeight = FontWeight.ExtraLight,
          fontSize = 16.sp,
          color = Color(COLOR_PRIMARY)
     )
}
```

- Input fields:

These fields use regex for input validation: 
```kotlin
@Composable
fun InputAmountInt(
     onChange: (String) -> Unit,
     label: String
) {
     var text by remember { mutableStateOf(TextFieldValue("")) }

     OutlinedTextField(
          value = text,
          onValueChange = {
               if(it.text.matches(Regex("\\d+"))) {
               text = it
               onChange(it.text)
               }
          },
          label = { Text(text = label) },
          colors = TextFieldDefaults.textFieldColors(
               textColor = Color(COLOR_PRIMARY),
               focusedIndicatorColor = Color(COLOR_PRIMARY),
               focusedLabelColor = Color(COLOR_PRIMARY),
               unfocusedLabelColor = Color(COLOR_PRIMARY),
               cursorColor = Color(COLOR_PRIMARY)
          )
     )
}
```

```kotlin
@Composable
fun InputAmountFloat(
     onChange: (String) -> Unit,
     label: String
) {
     var text by remember { mutableStateOf(TextFieldValue("")) }

     OutlinedTextField(
          value = text,
          onValueChange = {
               if(it.text.matches(Regex("-?\\d*\\.?\\d*"))) {
               text = it
               onChange(it.text)
               }
          },
          label = { Text(text = label) },
          colors = TextFieldDefaults.textFieldColors(
               textColor = Color(COLOR_PRIMARY),
               focusedIndicatorColor = Color(COLOR_PRIMARY),
               focusedLabelColor = Color(COLOR_PRIMARY),
               unfocusedLabelColor = Color(COLOR_PRIMARY),
               cursorColor = Color(COLOR_PRIMARY)
          )
     )
}
```

- Card text, which is used to display and manipulate data on each of the cards. It changes, based on the state:
     - if the user is not editing, then it just displays plain text,
     - if the user is editing, it displays a text field, which can then be modified and saved to the object
```kotlin
@Composable
fun CardText(
     text: String,
     weight: Float,
     label: String,
     isEditing: Boolean,
     onTextChange: (String) -> Unit
) {
     var text by remember { mutableStateOf(text) }

     if(!isEditing) {
          Text(
               text = text,
               color = Color(COLOR_PRIMARY),
               fontFamily = FontFamily.Monospace,
               fontWeight = FontWeight.ExtraLight,
               modifier = Modifier
                    .fillMaxWidth(weight)
          )
     }
     else {
          OutlinedTextField(
               value = text,
               onValueChange = { newText ->
                    text = newText
                    onTextChange(newText)
               },
               label = { Text(text = label) },
               colors = TextFieldDefaults.textFieldColors(
                    textColor = Color(COLOR_PRIMARY),
                    focusedIndicatorColor = Color(COLOR_PRIMARY),
                    focusedLabelColor = Color(COLOR_PRIMARY),
                    unfocusedLabelColor = Color(COLOR_PRIMARY),
                    cursorColor = Color(COLOR_PRIMARY)
               ),
               maxLines = 1,
               modifier = Modifier
                    .padding(10.dp)
                    .widthIn(max = 150.dp)
          )
     }
}
``` 

- Buttons:

Generate button:
```kotlin
@Composable
fun GenerateButton(onClick: () -> Unit) {
     Button(
          onClick = onClick,
          colors = ButtonDefaults.buttonColors(
               backgroundColor = Color.Transparent
          ),
          contentPadding = PaddingValues(0.dp),
          elevation = ButtonDefaults.elevation(0.dp, 0.dp, 0.dp, 0.dp, 0.dp)
     ) {
          GenericText("GENERATE")
     }
}
```

Edit button:
```kotlin
@Composable
fun EditButton(onClick: () -> Unit) {
     Button(
          onClick = onClick,
          colors = ButtonDefaults.buttonColors(
               backgroundColor = Color.Transparent,
               contentColor = Color(COLOR_PRIMARY)
          ),
          elevation = ButtonDefaults.elevation(0.dp, 0.dp, 0.dp, 0.dp, 0.dp)
     ) {
          Icon(
               imageVector = Icons.Rounded.Edit,
               contentDescription = null
          )
     }
}
```

Delete button:
```kotlin
@Composable
fun DeleteButton(onClick: () -> Unit) {
     Button(
          onClick = onClick,
          colors = ButtonDefaults.buttonColors(
               backgroundColor = Color.Transparent,
               contentColor = Color(COLOR_PRIMARY)
          ),
          elevation = ButtonDefaults.elevation(0.dp, 0.dp, 0.dp, 0.dp, 0.dp)
     ) {
          Icon(
               imageVector = Icons.Rounded.Delete,
               contentDescription = null
          )
     }
}
```
# 4. Examples of use
This section of the wiki will demonstrate for the user on how to use the application.

When you start the application, all of the fetched data from the scraper will be listed for the user:
<br><br/>
[[https://github.com/SloAir/repo-beta/blob/master/demo_images/data-parser/data-parser.png]] 

## 4.1 Editing the data
If there is available data on the screen, the user can then modify the fetched or generated data by clicking on the "pencil" icon. When clicked, the generic text will turn into text fields, which can be then modified accordingly. Data is then saved to the card or the object, when the user clicks on the "pencil" icon again. This will then turn the text fields back to the generic text, and the modified data will be saved and ready to be sent to the API:
<br></br>
[[https://github.com/SloAir/repo-beta/blob/master/demo_images/data-parser/edit.png]]

## 4.2 Sending the data
If there is available data to be sent, demonstrated in the previous picture, then the user can send the modified or unmodified data to the API endpoint, using the "Send" button:
<br><br/>
[[https://github.com/SloAir/repo-beta/blob/master/demo_images/data-parser/send-button.png]]
## 4.3 Generating the data
User can input the amount of the generated objects, that contain generated data. The user can as well input the parameters, such as minimal or maximal latitude, number of aircraft images, etc.:
<br></br>
[[https://github.com/SloAir/repo-beta/blob/master/demo_images/data-parser/generate.png]]

## 4.4 Sending the generated data
When the data is generated, it can then be sent to the API, using the before mentioned "Send" button:
<br></br>
[[https://github.com/SloAir/repo-beta/blob/master/demo_images/data-parser/generated-send.png]]