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
```
python -m venv venv
.\venv\Scripts\activate
```
This will enable local installation of all of the dependencies.

If the terminal returns an error **'cannot be loaded because running scripts is disabled on this system'**,
then open the Windows PowerShell as an administrator and run the following command:
```
Set-ExecutionPolicy RemoteSigned
```
The OS will then allow the script to run and you will be able to install the virtual environment normally.

## 1.2 Ubuntu
For activation of the virtual environment from your current directory, run the commands:
```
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
```
pip install -r dependencies.txt
```

## 1.4 Starting the server

To start the server, use the following command:
```
python manage.py runserver
```

or just run the server by using the following command in terminal (WINDOWS ONLY):
```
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


