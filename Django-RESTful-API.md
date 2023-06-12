Implementation of the REST-ful API that provides data manipulation operations to work with mongoDB and SloAir React application. API exists mainly as a service for data manipulation of flights above the Slovene airspace.

The API's architecture is written in Python's Django framework. It was created to manipulate specific data fetched from an unofficial [FlightRadar API](https://pypi.org/project/FlightRadarAPI/).

API supports following functionalities:
- data fetching (in JSON format, using FlightRadar API),
- data validation,
- data filtering,
- database CRUD operations,
- user creation and authentication.

<br></br>
# 1. Installation
You need to have Python3 installed on your computer to run the server.

## 1.1 Windows
For activation of the virtual environment from your current directory, run the commands:
```shell
python -m venv venv
.\venv\Scripts\activate
```
This will enable local installation of all of the dependencies.

If the terminal returns an error **'cannot be loaded because running scripts is disabled on this system'**,
then open the Windows PowerShell as an administrator and run the following command:
```shell
Set-ExecutionPolicy RemoteSigned
```
The OS will then allow the script to run and you will be able to install the virtual environment normally.

## 1.2 Ubuntu
For activation of the virtual environment from your current directory, run the commands:
```bash
virtualenv --python python3 venv
source venv/bin/actuvate
```

## 1.3 Dependencies

The API runs on the following dependencies:
- Django:
     - Django server,
     - Django REST Framework,
     - Django CORS Headers,
- mongoDB libraries:
     - PyMongo,
     - MongoEngine,
     - Django MongoEngine,
- requests,
- BCrypt,
- Python DotEnv,
- FlightRadar API.

For the installation of all of the needed dependencies on the virtual environment, run the following command:
```shell
pip install -r dependencies.txt
```

## 1.4 Starting the server

To start the server, use the following command:
```shell
python manage.py runserver
```

or just run the server by using the following command in terminal (WINDOWS ONLY):
```shell
python start.py
```
which will create a virtual environment for the user, download all of the dependencies and lastly, it will start the server.

<br></br>
# 2. Project structure
As said before, the API is written using the Django framework in Python.
The codebase is broken down into three different directories:

- Root directory,
- 'REST' directory,
- 'views' directory,

although we left some files and directories in the project, that we currently don't need, but may come in handy in the future. 

For clearer navigation, we used the Django's default and recommended project structure.

## 2.1 Root directory
This part of the project folder structure is the entrypoint into the service. It contains:
- a '.gitignore' file, 
- a 'dependencies.txt' file, which just lists all of the needed dependencies that the server runs on,  
- a '.env' file, which stores sensitive server data, 
- and two scripts:
     - manage.py, which services as the main entrypoint of the Django API,
     - start.py, which will create a virtual environment, download all of the dependencies and start the server. *(NOTE: This only works for the Windows OS)*

## 2.2 'rest' directory
The directory contains all of the application's infrastructure configuration files:
- settings.py:
     - database configuration,
     - middleware configuration,
     - dependency settings,
- urls.py:
     - data fetching URL routes,
     - database CRUD operation routes,

but besides the configuration files, it also contains the following files:
- radar.py:
     - data fetching,
     - first layer of data processing,
- data_processing.py:
     - JSON validation,
     - JSON filtering.

## 2.3 'views' directory
This directory contains various files that handle CRUD operations for database manipulation.

<br></br>
# 3. Codebase
Here, we will demonstrate the different functionalities of the source code.

## 3.1 Database configuration
Server needs to be properly configured, so that it connects to a remote mongoDB Atlas database.

Since the mongoDB is not *really* recommended to be used with a Django server, we had to make some modifications regarding the database's **engine**. Because Django is meant to be used with relational databases, we had to find a workaround. Passing a supported database as a dummy backend engine solves the problem (but we weren't able to access the Django's admin interface, because the database settings weren't '*properly configured*'). 

But because there are libraries that support Django - mongoDB interaction, this was not that big of a deal.

The following snippet demonstrates the connection to the database, using a global variable that can be accessed anywhere in the project for CRUD operations:
```python
db_name = os.environ.get('DB_NAME')
db_host = os.environ.get('DB_HOST')

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': 'dummy'
    }
}

MONGODB_DATABASES = {
    'default': {
        'NAME': db_name,
        'HOST': db_host
    },
}

mongoengine.connect(
    db=db_name,
    host=db_host
)

db = get_db()
```

## 3.2 URL Routing
For data flow, we created some endpoints that would receive the data and then process the request accordingly.

Here are some of the URL endpoints, saved in a Python list (as this is the format Django demands), which we implemented to serve the user:
```python
urlpatterns = [
    # login and register form for users
    path('register/', user_views.register, name='register_user'),
    path('login/', user_views.login, name='login_user'),
    path('logout/', user_views.logout, name='logout_user'),

    # API route for getting all of the FR data
    path('api/get/', data_views.get_from_fr, name='get_data'),

    # API user routes
    path('api/user/get/<str:username>', user_views.get_user, name='get_user'),
    path('api/user/post/', user_views.insert_user, name='post_user'),
    path('api/user/put/', user_views.update_user, name='put_user'),
    path('api/user/delete/<str:username>', user_views.delete_user, name='delete_user'),

    # API flight routes
    path('api/flight/get/', flight_views.get_all, name='get_flights'),
    path('api/flight/get/<str:flight_id>/', flight_views.get_flight, name='get_flight'),
    path('api/flight/post/', flight_views.insert_flight, name='post_flight'),
    path('api/flight/put/', flight_views.update_flight, name='put_flight'),
    path('api/flight/delete/<str:flight_id>/', flight_views.delete_flight, name='delete_flight'),
]
```

## 3.3 Data fetching
Using the unofficial FlightRadarAPI, created by [JeanExtreme002](https://github.com/JeanExtreme002), we got access to all of the current active flights across the globe.

### 3.3.1 Data filtering
First step was to filter out all of the flights, which were not above the predefined geographical bounds over Slovenia:

```python
def get_data():
     # get all existing flight_id from the DB
     db_flights = db.flights.find(
          {},
          {'flight_id': 1}
     )

     # setup custom bounds for Slovenia
     si_bounds = '46.66,13.51,45.66,16.19'
     lat_max, lon_min, lat_min, lon_max = map(float, si_bounds.split(','))

     # get all predefined zones -> extract Central Europe
     zones = fr.get_zones()
     ceur_bounds = fr.get_bounds(zones["europe"]["subzones"]["ceur"])
     ceur_flights = fr.get_flights(bounds=ceur_bounds)

     # get flight_id for flights in SLO airspace ATM
     si_flights = []
     for flight in ceur_flights:
          if lat_min <= flight.latitude <= lat_max and lon_min <= flight.longitude <= lon_max:
               si_flights.append(flight.id)

     # time_intervals for timestamps
     time_interval = 120
     cum_interval = 150
```

Second step was to check, if:
- aircrafts were airbound or idle (grounded),
- flights already exist inside of the database,

and then adjust the existing flights' trails, add them to a new JSON array and send the data to the web application. Second part of the function is implemented by the following algorithm:
```python
for si_flight_id in si_flights:
     # get_flight_details
     details = fr.get_flight_details(si_flight_id)

     # "aircraft" is a GROUND vehicle -> ignore
     if 'model' in details['aircraft'] and 'code' in details['aircraft']['model']:
          if details["aircraft"]["model"]["code"] == 'GRND':
               continue

     # adjust time intervals to the amount of data inside the trail -> COULD CHANGE!
     trail_len = len(details["trail"])
     if trail_len > 100:
          time_interval = 180
          cum_interval = 240

     # eliminate unmatching trail if flight was close to leaving bounds;
     # got matched a few seconds ago -> trail updates every few seconds
     valid_index = 0
     for i in range(trail_len):
          valid_index = i
          if lat_min <= details["trail"][i]['lat'] <= lat_max and lon_min <= details["trail"][i]['lng'] <= lon_max:
               break
     if valid_index == trail_len:
          details["trail"] = []
          break
     else:
          details["trail"] = details["trail"][i:]

     # if flight exists; updated trail and add to si_flight_details
     if si_flight_id in db_flights:
          trail_len = len(details["trail"])

          # get first trail object inside bounds
          new_trail = {}
          for i in range(trail_len):
               if (lat_min <= details["trail"][i]['lat'] <= lat_max and
               lon_min <= details["trail"][i]['lng'] <= lon_max
               ):
               new_trail = details["trail"][i]
               break

     # if flight does not exist
     else:
          valid_trail = []

          # cumulative diff -> if diff < time_interval
          cum_diff = 0

          for i in range(trail_len):
               if (lat_min <= details["trail"][i]['lat'] <= lat_max and
               lon_min <= details["trail"][i]['lng'] <= lon_max
               ):
               if i == 0:
                    valid_trail.append(details["trail"][i])
               else:
                    diff = details["trail"][i - 1]['ts'] - details["trail"][i]['ts']
                    if diff >= time_interval:
                         if cum_diff + diff >= cum_interval:
                              valid_trail.append(details["trail"][i - 1])
                         else:
                              valid_trail.append(details["trail"][i])
                         cum_diff = 0
                    else:
                         cum_diff += diff
                         if cum_diff >= time_interval:
                              valid_trail.append(details["trail"][i])
                              cum_diff = 0
               else:
               break

          details["trail"] = valid_trail
          si_flight_details.append(details)

return si_flight_details
```

## 3.4 Data validation
For JSON to contain useful data about flights, we implemented functions that validate data accordingly to our demands.

This is just one of the examples, where a function validates the structure of a JSON object. It checks if the needed fields exist inside of the object:
```python
# function checks if the JSON object contains all of the required fields
def validate_aircraft_data(data):
    aircraft_data = data['aircraft']

    if not aircraft_data:
        return False

    aircraft_fields = [
        'model',
        'registration',
        'mages'
    ]

    for k in aircraft_fields:
        if k not in aircraft_data:
            return False

    model_fields = [
        'code',
        'text'
    ]

    for k in model_fields:
        if k not in aircraft_data['model']:
            return False

    return True
```

## 3.5 JSON object data filtering
This is the second layer of data filtering, but it is performed on every JSON object that is stored in a list, returned from the '***get_data()***' function. It deletes unnecessary fields from the object, that won't be stored into the database.

Here is a snippet of a function:
```python
# function returns a processed JSON object of an aircraft as a dictionary
def process_aircraft_data(data):
    if not data['aircraft']:
        return None

    aircraft_data = data['aircraft']

    # if JSON structure is not correct, return
    if not validate_aircraft_data(aircraft_data):
        return None

    # return None, if no info
    if not aircraft_data:
        return None

    # list of unnecessary fields we want to delete
    unnecessary_fields = [
        'countryId',
        'age',
        'msn',
        'hex'
    ]

    for k in unnecessary_fields:
        if k in aircraft_data:
            # delete unnecessary fields
            del aircraft_data[k]

    # check if 'images' field exists
    if aircraft_data['images']:
        image_fields = [
            'large',
            'medium',
            'thumbnails'
        ]

        for k in image_fields:
            if k in aircraft_data['images']:
                images = aircraft_data['images'][k]
                del aircraft_data['images']
                aircraft_data['images'] = images

    aircraft_data['flightHistory'] = [{'flightId': data['identification']['id']}]

    return aircraft_data
```

## 3.6 Saving fetched data
The data we obtained needs to be saved in the database. We created an URL endpoint on the API, which performs a **GET** request, that handles all of the processing and then sends the fetched data to **POST** routes, that insert or update data accordingly.

Here is the function that gets called, when a **GET** request is sent to '*/api/get/*' endpoint:
```python
# function returns JSON data of all the flights above Slovenian airspace
def get_from_fr(request):
    if request.method != 'GET':
        return JsonResponse({'error': 'Unsupported request method.'})

    si_flight_details = radar.get_data()
    # data = fr.get_flight_details('301962bc')
    data_array = []

    # process all of the data; clean-up and add to an array of dictionaries
    for si_flight in si_flight_details:

        aircraft_data = data.process_aircraft_data(si_flight)
        origin_airport_data = data.process_origin_airport_data(si_flight)
        destination_airport_data = data.process_destination_airport_data(si_flight)
        airline_data = data.process_airline_data(si_flight)
        flight_data = data.process_flight_data(si_flight)

        data_json = {
            'aircraft': aircraft_data,
            'originAirport': origin_airport_data,
            'destinationAirport': destination_airport_data,
            'airline': airline_data,
            'flight': flight_data
        }

        # send POST requests to the routes for insertion
        if aircraft_data is not None:
            requests.post(
                os.environ.get('SERVER_URL') + 'api/aircraft/post/',
                json=aircraft_data
            )
        
        if airline_data is not None:
            requests.post(
                os.environ.get('SERVER_URL') + 'api/airline/post/',
                json=airline_data
            )

        if origin_airport_data is not None:
            requests.post(
                os.environ.get('SERVER_URL') + 'api/airport/post/',
                json=origin_airport_data
            )

        if destination_airport_data is not None:
            requests.post(
                os.environ.get('SERVER_URL') + 'api/airport/post/',
                json=destination_airport_data
            )

        if flight_data is not None:
            requests.post(
                os.environ.get('SERVER_URL') + 'api/flight/post/',
                json=flight_data
            )

        data_array.append(data_json)

    # safe=false -> data is NOT a dictionary
    response = JsonResponse(data_array, safe=False)

    return response
```

Function returns a JSON array of objects, which contain data, broken down into smaller 'components'. This data then gets displayed dynamically on the React application, where user can view and access through visualization on a map, and can see the details of airports, airlines and aircrafts in a table.

## 3.7 CRUD operations
To manipulate data in mongoDB, we had to implement functions that perform CRUD operations:
- **GET** (read one or all of the objects in a collection),
- **POST** (insert one object to a collection),
- **PUT** (update a document in a collection),
- **DELETE** (delete a document from a collection).

These requests are stored in request's headers, and get properly handled inside of the CRUD functions.

For demonstration, we will describe CRUD implementation for just one collection, since all of the collections implement the methods in the same way (although there are minor differences, which are type-specific).

### 3.7.1 **GET**
When a **GET** request gets called, the data from the database gets returned as an JSON object or a JSON array.

There are two different **GET** request implementations in our code:
- for a single object from a collection,
- for all of the objects from a collection.

This way, we get more flexibility when visualizing the data on the React application.

Here, we access all of the objects inside of the ***aircrafts*** collection:
```python
# function gets all of the aircrafts from the database
def get_all(request):
    if request.method != 'GET':
        return JsonResponse({'error': 'Unsupported request method.'})

    aircrafts = db.aircrafts.find({})

    if not aircrafts:
        return JsonResponse({'error': 'Aircrafts collection is empty.'})

    aircrafts_list = [aircraft for aircraft in aircrafts]
    for aircraft in aircrafts_list:
        aircraft['_id'] = str(aircraft['_id'])

    return JsonResponse(aircrafts_list, safe=False)
```

This function:
- takes header of the request as the parameter (in which object's data and other metadata is stored),
- checks if the request method corresponds to the required request method, in this case **GET**,
- fetches all of the objects from the database as a JSON array, and then checks if the array is not empty,
- casts the ID's 'ObjectId' type to string, so the object can be returned as a JSON string.

Here, we access one of the documents of the ***aircrafts*** collection:
```python
# function gets all of the aircraft data from the database
def get_aircraft(request, aircraft_registration):
    if request.method != 'GET':
        return JsonResponse({'error': 'Unsupported request method.'})

    aircraft = db.aircrafts.find_one({'registration': aircraft_registration})

    if not aircraft:
        return JsonResponse({'error': 'Aircraft not found.'})

    aircraft['_id'] = str(aircraft['_id'])

    return JsonResponse(aircraft)
```

This function:
- takes two parameters:
     - header of the request as the parameter (in which object's data and other metadata is stored),
     - registration number of the aircraft, for which we want to read the data,
- checks if the request method corresponds to the required request method, in this case **GET**,
- fetches the object from the database as a JSON object, and then checks if the object is not empty,
- casts the ID's 'ObjectId' type to string, so the object can be returned as a JSON string.

### 3.7.2 **POST**
When a **POST** request gets called, then the JSON data gets stored to the database as a document.

Here, we save the object's data:
```python
# function inserts an aircraft into the database
def insert_aircraft(request):
    if request.method != 'POST':
        return JsonResponse({'error': 'Unsupported request method.'})

    data = json.loads(request.body)
    registration_number = data['registration']

    if data is None:
        return JsonResponse({'error': 'Data is missing.'})

    # if the aircraft already exists, redirect to PUT URL
    if db.aircrafts.find_one({'registration': registration_number}):
        requests.put(os.environ.get('SERVER_URL') + 'api/aircraft/put/', json=data)
        return JsonResponse({'message': 'Redirected to PUT'})
    else:
        data['created'] = int(time.time())
        data['modified'] = int(time.time())
        db.aircrafts.insert_one(data)

    return JsonResponse({'message': 'Aircraft inserted successfully.'})
```

This function:
- takes header of the request as the parameter (in which object's data and other metadata is stored),
- checks if the request method corresponds to the required request method, in this case **POST**,
- stores the JSON object as a dictionary and then checks, if the data actually exists,
- processes the data accordingly:
     - if the document with the specified '**registration**' value already exists in the database, it redirects the data to a **PUT** route,
     - else it stores the data as a new document in a database:
          - '**created**' and '**modified**' properties are introduced.

### 3.7.3 **PUT**
When a **PUT** request gets called, then the according document gets updated in the database.

Here, we update the object's data:
```python
# function updates an aircraft in the database
def update_aircraft(request):
    if request.method != 'PUT':
        return JsonResponse({'error': 'Unsupported request method.'})

    data = json.loads(request.body)
    data['modified'] = int(time.time())

    if data is None:
        return JsonResponse({'error': 'Data is missing.'})

    aircraft_id = data.pop('_id', None) 
    if aircraft_id:
        # Convert the aircraft_id string to ObjectId
        aircraft_id = ObjectId(aircraft_id)

        db.aircrafts.update_one(
            {'_id': aircraft_id},
            {
                '$set': {k: v for k, v in data.items() if k != 'flightHistory'},
                '$addToSet': {'flightHistory': {'flightId': data['flightHistory'][0]['flightId']}}
            }
        )

        return JsonResponse({'message': 'Aircraft updated successfully!'})

    else:
        return JsonResponse({'error': 'Invalid aircraft ID.'})
```

This function:
- takes header of the request as the parameter (in which object's data and other metadata is stored),
- checks if the request method corresponds to the required request method, in this case **PUT**,
- stores the JSON object as a dictionary and then checks, if the data actually exists,
- updates the document's data, and pushes the non-existing trail (which are not yet stored in the database) values to the set of values.

### 3.7.4 **DELETE**
When a **DELETE** request gets called, then the according document gets deleted from the database.

Here, we delete an object from the database:
```python
# function deletes an aircraft from the database that matches the aircraft's registration number
def delete_aircraft(request, aircraft_registration):
    if request.method != 'DELETE':
        return JsonResponse({'error': 'Unsupported request method.'})

    if not db.aircrafts.delete_one({'registration': aircraft_registration}):
        return JsonResponse({'error': 'Could not delete'})

    return JsonResponse({'message': 'Aircraft deleted successfully.'})
```

This function:
- takes two parameters:
     - header of the request as the parameter (in which object's data and other metadata is stored),
     - registration number of the aircraft, for which we want to delete,
- checks if the request method corresponds to the required request method, in this case **DELETE**,
- deletes the aircraft from the database:
     - returns '*Successful*', if it exists,
     - otherwise it returns an error.

## 3.8 User authentication
We implemented an user authentication system, which authenticates the user according to it's secret key. It uses a clearance concept, where a superuser (the administrator) has an unique key, which gives the user ability to use **edit** and **delete** operations in the React application, whereas the common user has no ability to use those operations.

### 3.8.1 Registration
When a new user wants to create an account, he/she fills out a form, which gets sent to the server. The server then handles the user's inputted data to check if the user already exists inside of the database and handles the result accordingly on the application.

```python
def username_exists(username):
    user = db.users.find_one({'username': username})

    if user is None:
        return False

    return True


def email_exists(email):
    user = db.users.find_one({'email': email})

    if user is None:
        return False

    return True
```

These functions check, if the username or email already exist inside of the database. If they exist, the user that wants to register has to change the data, so that a new account can be created.

```python
def create_user(username, email, password):
    if (
        username == '' or
        email == '' or
        password == ''
    ):
        return None

    hashed_password = make_password(password)

    authentication_key = generate_random_string(KEY_LENGTH)

    user = {
        'username': username,
        'email': email,
        'password': hashed_password,
        'authenticationKey': authentication_key
    }

    return user
```

This function:
- checks if the input is not empty,
- hashes the password,
- creates a unique 'clearance' key,
- creates an user object and returns it.

```python
def register(request):
    if request.method != 'POST':
        return JsonResponse({'error': 'Unsupported request method.'})

    data = json.loads(request.body)

    if data is None:
        return JsonResponse({'error': 'Data is missing.'})

    username = data['username']
    email = data['email']
    password = data['password']
    repeat_password = data['repeat_password']
    if username_exists(username) or email_exists(email):
        return JsonResponse({'error' : 'User already exists'})

    if not match_password(password, repeat_password):
        return JsonResponse({'error' : 'Pass no match'})

    user = create_user(
        username,
        email,
        password
    )

    response = requests.post(
        os.environ.get('SERVER_URL') + 'api/user/post/',
        json=user
    )

    return JsonResponse(response.json())
```

This function:
- checks if the request method corresponds to the required request method, in this case **POST**,
- stores the JSON object as a dictionary and then checks, if the data actually exists,
- checks if the received username or email exist in the database,
- checks if the passwords match,
- creates a new user,
- inserts the user into the database.

### 3.8.2 Login
We implemented a login system, where user fills out a login form and sends the data over to the server, where the server authenticates the user, if the user sent over the correct credentials.

```python
def login(request):
    if request.method != 'POST':
        return JsonResponse({'message': 'Unsupported request method.'})

    data = json.loads(request.body)

    if data is None:
        return JsonResponse({'error': 'Data is missing.'})

    username = data['username']
    password = data['password']

    user = db.users.find_one({'username': username})

    if user is None:
        return JsonResponse({'message': 'User not found.'})

    if not check_password(password, user['password']):
        return JsonResponse({'message': 'Incorrect password.'})

    user['_id'] = str(user['_id'])

    return JsonResponse({'user': user})
```

This function:
- checks if the request method corresponds to the required request method, in this case **POST**,
- stores the JSON object as a dictionary and then checks, if the data actually exists,
- checks if the received username exists in the database,
- compares the passwords,
- returns a JSON object of the user back to the application.

<br></br>
# 4. mongoDB
For this project, we decided to use the relational database as our foundation for storing data. Because the data is being manipulated and transmitted to/from React application in JSON format, it made sense to go with mongoDB, since it stores data in JSON format, which makes it easy to manipulate.

Even though it is a non-relational database, it still gives you the ability to reference objects from different collections using foreign keys, which still come in handy, when performing CRUD operations on documents.

But since Django supports relational databases by default, it would be a better option to use a relational database or a different framework (Express or Flask).

## 4.1 Collections
We created collections in our database that would correspond to the data we were fetching and storing.
These collections include:
- users,
- aircrafts,
- airlines,
- airports,
- flights,
- schedules:
     - arrivals,
     - departures.

# 5. Connection with the Data parser
API also includes functions that handle and process data, that gets sent from our Kotlin application, that scrapes the flight data from [Jože Pučnik Airport](https://www.lju-airport.si/sl/)'s website.

This data can be then sent to the API, which then gets stored in the database, in separate collections from the ***airport*** collection.
