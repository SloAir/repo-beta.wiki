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
"@Serializable" is added to the classes so they can be serialized/deserialitzed to/from JSON using another Kotlin library.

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
...
```



