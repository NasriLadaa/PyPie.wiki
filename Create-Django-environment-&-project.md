

## 1. Create virtual environment, activate it, then install Django inside it
<pre>python -m venv djangoPy3Env
call djangoPy3Env\Scripts\activate (use source instead of call, if you are using gitbash)
pip install Django==2.2.4
pip install mysql
pip install bcrypt
</pre>


## 2. Create your project in some directories, then go to the project folder, as follows:
	django-admin startproject your_project_name_here
	cd your_project directory

## 3. Run the server using the following command then open it in the browser: 
	py manage.py runserver
	http://127.0.0.1:8000/

## 4. For every app we want to add to our project, we'll do the following:
	your_project_name_here> py manage.py startapp your_app_name_here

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
     py manage.py runserver


## Notes: 

1. Static Files:        {% load static %}
2. Form Submission:   {% csrf_token %}

* Install mysql community and mysql workbench in order to move the project to mysl instead of sqlite. install inside environment and modify setting.py file.
`pip install mysql`

* Database stagging step (convert py code to an actual pure sql query through ORM)
`py manage.py makemigrations`

* Execute the changes into DB
`py manage.py migrate`

* For py shell scripting 
`py manage.py shell`
