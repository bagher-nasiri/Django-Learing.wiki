1. Install Python
2. run python or python3 for test python is installed or no
3. Installing an official release with pip
* 1. Creating Virtual Environments
> `python -m venv tutorial-env`
*  2. Active Virtual Environment
> `source tutorial-env/bin/activate`
4. After you’ve created and activated a virtual environment, enter the command:
> python -m pip install Django`
5. Verifying
> import django

>  print(django.get_version())

or
> python -m django --version
6. Creating a project
> django-admin startproject mysite

7. The development server
> python manage.py runserver [port]


