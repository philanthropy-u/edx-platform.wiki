We had to make some core changes in order to fix inconsistencies appeared for inactive users in new reg-flow. 

[LP-1804](https://philanthropyu.atlassian.net/browse/LP-1804)

[edx-platform PR](https://github.com/philanthropy-u/edx-platform/pull/1402)

Two main core changes includes:
1. Give access to inactive user to a course in order to allow him to enroll and unenroll from a course. 
2. Created a new auth mixin **AllowInActiveUserAuthMixin** and used **OAuth2AuthenticationAllowInactiveUser** and **SessionAuthenticationAllowInactiveUser** instead of **OAuth2Authentication** and **SessionAuthentication** in order to allow inactive user to Get and Update Teams.Also allow inactive user with staff access for course to get and delete members in a team. 