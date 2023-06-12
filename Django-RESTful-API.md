Implementation of the REST-ful API that provides data manipulation operations to work with mongoDB and SloAir React application.

The API's architecture is written in Python's Django framework. It was created to manipulate specific data fetched from an unofficial [FlightRadar API](https://pypi.org/project/FlightRadarAPI/).

API supports following functionalities:
- data fetching (in JSON format, using FlightRadar API),
- data validation,
- data filtering,
- database CRUD operations,
- user creation and authentication.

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

To start the server, use the following command:
```
python manage.py runserver
```