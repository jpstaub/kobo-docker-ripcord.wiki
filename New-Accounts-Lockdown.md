If running KoboToolbox on the web there is a need to lock down the ability to create new accounts. KoboToolbox makes use of Django to provide user registration. [Click here](http://www.tangowithdjango.com/book17/chapters/login_redux.html) for information about Django user registration. 

The, `settings.py`, referred to in the Django documentation can be found in the following location for KoboToolbox:
``` 
kobodockerripcord_kpi_1 >> srv/src/kpi/kobo/settings.py
```
Enter the running `kobodockerripcord_kpi_1` container with:
```
$ docker exec -it kobodockerripcord_kpi_1 /bin/bash
```
The following code block is the block of interest:
```
# http://django-registration-redux.redthedocs.org/en/latest/quickstart.html#settings
REGISTRATION_OPEN = True        # If True, users can register
ACCOUNT_ACTIVATION_DAYS = 7     # One-week activation window; you may, of course, use a different value.
REGISTRATION_AUTO_LOGIN = True  # If True, the user will be automatically logged in.
LOGIN_REDIRECT_URL = '/rango/'  # The page you want users to arrive at after they successful log in
LOGIN_URL = '/accounts/login/'  # The page users are directed to if they are not logged in,
                                # and are trying to access pages requiring authentication
```
Make the following change to shut down the creation of new accounts:
```
REGISTRATION_OPEN = False 
```
Use [nano](https://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/) to make the edit above.
```
$ nano srv/src/kpi/kobo/settings.py
```
Exit the `kobodockerripcord_kpi_1` container with:
```
$ exit
```
Restart the KoBo instance with:
```
$ docker-compose restart
```
New account creation should now be locked down.
