.
Create a username and password for /admin, do the following steps:
* Activate the environment 
* Navigate to the project manage.py file
* Run the following command `python manage.py createsuperuser`
* Then file the username, password, and email.
* Navigate to http://localhost:8000/admin and login to the Django administration. 
* In admin.py add the following line.

<pre>
from django.contrib import admin
from .models import User

admin.site.register(User)
</pre>

*Run <pre>
py manage.py makemigrations 
py manage.py migrate
</pre>

You're ready now to use Django Administration.