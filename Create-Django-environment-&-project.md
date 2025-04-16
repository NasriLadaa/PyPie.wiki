

## 1. Create virtual environment, activate it, then install Django inside it
	python -m venv djangoPy3Env
	call djangoPy3Env\Scripts\activate 
	pip install Django==2.2.4

## 2. Create your project in some directories, then go to the project folder, as follows:
	django-admin startproject your_project_name_here
	cd your_project directory

## 3. Run the server using the following command then open it in the browser: 
	python manage.py runserver
	http://127.0.0.1:8000/

## 4. For every app we want to add to our project, we'll do the following:
	your_project_name_here> python manage.py startapp your_app_name_here

## 5. For file settings.py, add the App to the  INSTALLED_APPS dictionary as follows:
	INSTALLED_APPS  = [       'your_app_name_here', 

## 6. in the project  urls.py, add URL of your app
	from django.urls import path, include
	urlpatterns = [ 	    path('', include('your_app_name_here.urls'))]

## 7. in the App, create file called urls.py, add the URL
	from django.urls import path     
	from . import views
	urlpatterns = [ path('', views.index),   ]

## 8. Then in our app's views.py file, put a function called index 
	from django.shortcuts import render, HttpResponse
	def index(request):
    	    return HttpResponse("this is the equivalent of @app.route('/')!")

## 8. Run Server
     python manage.py runserver


## Notes: 

1. Static Files:        {% load static %}
2. Form Submission:   {% csrf_token %}

* Install mysql community and mysql workbench in order to move the project to mysl instead of sqlite. install inside environment and modify setting.py file.
`pip install mysql`

* Database stagging step (convert py code to an actual pure sql query through ORM)
`py mange.py makemigrations`

* Execute the changes into DB
`py mange.py migrate`

* For py shell scripting 
`py mange.py shell`

Create username and password for /admin, do the following steps:
* Activate the environment 
* Navigate to project manage.py file
* Run the following command `python mange.py createsuperuser`
* Then file the username, password and email.
* Navigate to http://localhost:8000/admin and login to the Django administration. 
* In admin.py add the following line.

<pre>
from django.contrib import admin
from .models import User

admin.site.register(User)
</pre>
