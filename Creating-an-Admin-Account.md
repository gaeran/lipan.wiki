Creating an Admin account in Lipan

To create a Lipan admin account on your Lipan server, just follow the standard procedure for Django superuser accounts.

In the root directory of Lipan, use the following command:

     python manage.py createsuperuser

From there, complete the prompts for the following data:
* admin username
* admin password
* admin email address 

Once this is completed, you can simply go to http://<root directory>/admin/ to access Lipan's admin features.

For additional guidance, please refer to:
https://tutorial.djangogirls.org/en/django_admin/