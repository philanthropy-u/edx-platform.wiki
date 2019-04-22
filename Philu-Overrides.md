This page is to document all the overrides we have made to core edX code.

## Changes after this are not documented for edx update

## Add python package to override teams creation serializer

* **/edx-platform/lms/djangoapps/philu_overrides/teams**

We need to make language and country fields mandatory to meet the AC of [LP-1346](https://philanthropyu.atlassian.net/browse/LP-1346) Fields to be changed both on front-end and back-end. To avoid change in model we are overriding serializers for teams.