## Enable Team Configuration per course
To enable team configuration for any course. 
Go to Studio -> Course -> Settings -> Advanced Settings -> Teams Configuration, and paste the following JSON text.

```
{
    "topics": [
        {
            "id": "AsiaPacific",
            "name": "Asia and the Pacific",
            "description": "For learners operating in Asia and the Pacific."
        },
        {
            "id": "MiddleEastNorthAfrica",
            "name": "Middle East and North Africa",
            "description": "For learners operating in the Middle East and North Africa."
        },
        {
            "id": "EuropeWestAsia",
            "name": "Europe and West Asia",
            "description": "For learners operating in Europe and West Asia."
        },
        {
            "id": "AmericasCaribbean",
            "name": "Americas and the Caribbean",
            "description": "For learners operating in the Americas and the Caribbean."
        },
        {
            "id": "SubSaharanAfrica",
            "name": "Sub Saharan Africa",
            "description": "For learners operating in Sub Saharan Africa."
        }
    ],
    "max_team_size": 8
}
```

## View courses on `/courses` page
Many times after a new Open edX installation, no courses are seen on the main courses page. If you can't see any courses on the `/courses` page on open edx, do the following steps.

1. Create a new file in `edx-platform/lms/envs/` and name it `private.py`
2. Paste the following code into this file

```
from devstack import *

ENABLE_COMPREHENSIVE_THEMING = True
COMPREHENSIVE_THEME_DIRS = ['/edx/src/philu-edx-theme/edx-platform']
FEATURES['ENABLE_COURSE_DISCOVERY'] = False
```
3. Restart the edX server.

Now you should be able to view the courses on main courses page.

## Enable menu item in sidebar course overview page
To add entry in menu item in sidebar menu on course overview page not only requires just an addition of that item in html page, but on edx you need to enable that entry from settings and than re-install edx-platform and than compile sass. Following are the steps to follow.
1. Register your menu item in 'setup.py'
```"my_badges = openedx.features.badging.tabs:BadgingTab"```
2. make lms-shell
3. source /edx/app/edxapp/vene/edxapp/bin/activate
4. pip install -e /edx/app/edxapp/edx-platform
5. Build assets: paver update_assets
6. Compile Sass: ./manage.py lms --settings=devstack_docker compile_sass