# Changes made in edX core


## Title: how to document a core change
This is a description of the core change
##### Why this core change is inevitable?
The reason why this core change is inevitable.
##### Why you can't move this change to `philu_overrides`?
The reason why this core change can't be moved to philu_overrides.
##### Link of the ticket?
[LP-XXXX](https://philanthropyu.atlassian.net/browse/LP-XXXX)
##### Link of the PR?
[PR](https://philanthropyu.atlassian.net/browse/LP-XXXX)
*****













## Tinymce visual editor
We need to make few changes in our core to meet the AC of [LP-1257](https://philanthropyu.atlassian.net/browse/LP-1257)
1. common/lib/xmodule/xmodule/js/src/html/edit.coffee **(add heading1, heading2, custom body classes, plugins and enabled menubar)** 
2. common/static/css/tinymce-content-philu-overrides.css **(add new custom file)**
3. cms/envs/common.py **(link above .css file to tinymce pipeline)**

## SSO integrations

* **lms/static/js/student_account/views/LoginView.js(167),**
* **lms/static/js/student_account/views/RegisterView.js(118)**
* **lms/templates/student_account/form_status.underscore(1)**
* **openedx/core/djangoapps/user_api/views.py(113)**

We had to customize these files to customize(both the text and the styling) messages on Login and Registration pages in the case where the user continues using facebook and doesn't have a corresponding Philu account.
REF:  [LP-1270](https://philanthropyu.atlassian.net/browse/LP-1270),  [LP-1272](https://philanthropyu.atlassian.net/browse/LP-1272)

* **common/djangoapps/third_party_auth/pipeline.py(105)**

We had to add AUTH_ENTRY_REGISTER_V2 for split registration flow  [LP-1306](https://philanthropyu.atlassian.net/browse/LP-1306)


## Certificate Social sharing

* **/edx-platform/lms/djangoapps/certificates/views/webview.py(572)**

We need to make a few changes in our core to meet the AC of [LP-1199](https://philanthropyu.atlassian.net/browse/LP-1199) We have to change certificate social sharing context so we overrode the function `_update_social_context` and used the override version at line 572 to of the mentioned file.

## Changes after this are not documented for edx update

## Change Imports for teams creation serializers

* **/edx-platform/lms/djangoapps/teams/views.py(42-49)**

We need to make language and country fields manadatory to meet the AC of [LP-1346](https://philanthropyu.atlassian.net/browse/LP-1346) for that we write our serializer. After that we change core import with our serializer.


## Change Imports for teams creation serializers

* **/edx-platform/lms/djangoapps/teams/views.py(42-49)**

We need to make language and country fields manadatory to meet the AC of [LP-1346](https://philanthropyu.atlassian.net/browse/LP-1346) for that we write our serializer. After that we change core import with our serializer.


## Remove Optional Characteristics Text from teams creation page

* **/edx-platform/lms/djangoapps/teams/static/teams/templates/edit-team.underscore(31)**

We need to remove Optional Characteristics text to meet the AC of [LP-1346](https://philanthropyu.atlassian.net/browse/LP-1346) for that we delete "Optional Characteristics" heading and below text.


***
**Below are the changes after edX upgrade SPIKE**
***


## Add validation for language and country for teams

* **/edx-platform/lms/djangoapps/teams/static/teams/js/views/edit_team.js(59-61, 69-71, 156-157, 187-201)**

Add front-end validation for language and country to meet the AC of [LP-1346](https://philanthropyu.atlassian.net/browse/LP-1346). Add labels "(Required) *" in front of language and country field and removed "required: false" from fields initialization.

## Track Event for Registration - Page 0

* **/edx-platform/lms/static/js/student_account/views/RegisterView.js (114-117)**

Add event tracking code to meet the AC of [LP-1431](https://philanthropyu.atlassian.net/browse/LP-1431) & [LP-1549](https://philanthropyu.atlassian.net/browse/LP-1549).

## Track GTM Event for Video

* **/edx-platform/common/lib/xmodule/xmodule/js/src/video/04_video_control.js (156-166)**

Updated **updateVcrVidTime** JS function to meet the requirements of [LP-1444](https://philanthropyu.atlassian.net/browse/LP-1444).


## Display Due date for all XBlocks that are problem Type
* **/common/lib/xmodule/xmodule/vertical_block.py (Changes on line# 15, 62, 76)

Updated **vertical_block.py** to meet the needs of [LP-1417](https://github.com/philanthropy-u/edx-platform/pull/1065)


## Add new page url for cms -> auto-rerun functionality
* ** cms/urls.py url(r'', include('openedx.features.cms.urls')), (Changes on line# 70)

Updated **urls.py** to meet the needs of [LP-1499](https://github.com/philanthropy-u/edx-platform/pull/1499)

## Fix inconsistencies on LMS to enable a new reg-flow inactive user

We had to make some core changes in order to fix inconsistencies appeared for inactive users in new reg-flow. Overriding of these methods is not possible as changes are deep inside edx code and overriding would also led to same amount of core change.

[LP-1804](https://philanthropyu.atlassian.net/browse/LP-1804)

[edx-platform PR](https://github.com/philanthropy-u/edx-platform/pull/1402)

Two main core changes includes:
1. Give access to inactive user to a course in order to allow him to enroll and unenroll from a course. 
2. Created a new auth mixin **AllowInActiveUserAuthMixin** and used **OAuth2AuthenticationAllowInactiveUser** and **SessionAuthenticationAllowInactiveUser** instead of **OAuth2Authentication** and **SessionAuthentication** in order to allow inactive user to Get and Update Teams.Also allow inactive user with staff access for course to get and delete members in a team. 

## Postfix import cdn_link in cms
In `cms.envs.common` CDN_LINK is imported from `lms.envs.common`
##### Why this core change is inevitable?
In the unit test ticket of LP-2254, CDN_LINK had to be accessed in two places, one in the context processor, and other in the test itself. Keeping in mind the clean code standards, it was decided that CDN_LINK would be moved to `lms.djangoapps.philu_overrides.constants.py` from `lms.djangoapps.philu_overrides.context_processor.py`.

Once this transition was made, CMS, upon running, started to throw an error: `edx.devstack.studio | AttributeError: 'Settings' object has no attribute 'CDN_LINK'`. The reason behind is that CMS also accesses the `lms.philu_overrides.constants.py`, file to access another constant and in the cms settings, CDN_LINK is not defined.
##### Why you can't move this change to `philu_overrides`?
The reason why this core change can't be moved to philu_overrides is that the change need to be made in the settings file, not the actual codebase.
##### Link of the ticket:
[LP-2254](https://philanthropyu.atlassian.net/browse/LP-2254)
##### Link of the PR:
[PR](https://philanthropyu.atlassian.net/browse/LP-1791)

### [LP-2452 User is unable to get specialization certificate.](https://github.com/philanthropy-u/edx-platform/wiki/LP-2452-User-is-unable-to-get-specialisation-certificate.)

***
[LP-2452](https://philanthropyu.atlassian.net/browse/LP-2452)

Because of the bug in the `award_program_certificates` task, we have to make few core changes in the below mentioned files.

1. openedx/core/djangoapps/certificates/api.py
2. openedx/core/djangoapps/programs/utils.py

**What you have changed.**

1. Added logging to log details for the `award_program_certificates` celery task.
2. Made few core changes to fix the issue.

[Here](https://github.com/philanthropy-u/edx-platform/pull/1892) is the PR under which we have made these changes.
***