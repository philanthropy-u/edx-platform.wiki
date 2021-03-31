# Changes made in edX Ironwood core

## Title: how to document a core change
This is a description of the core change. Please also include file path.
- path/of/file1
##### Why this core change is inevitable?
The reason why this core change is inevitable.
##### Why you can't move this change to `philu_overrides`?
The reason why this core change can't be moved to philu_overrides.
##### Link of the ticket?
[LP-XXXX](https://philanthropyu.atlassian.net/browse/LP-XXXX)
##### Link of the PR?
[PR](https://philanthropyu.atlassian.net/browse/LP-XXXX)
*****


## Remove code to hide password field in case of registration through third party auth providers. 
- openedx/core/djangoapps/user_api/api.py
##### Why this core change is inevitable?
PhilU requires password even in case of registration through third party auth providers.
##### Why you can't move this change to `philu_overrides`?
We only remove the code to hide password field.
##### Link of the ticket?
No ticket has been created for this. It was an issue reported by QA while testing edX upgrade(ironwood)
##### Link of the PR?
[Show password field in case of registration via third party auth providers](https://github.com/philanthropy-u/edx-platform/pull/1188/)
*****


## Add `passed` in context for philu theme 
- lms/djangoapps/courseware/views/views.py
##### Why this core change is inevitable?
Philu theme template needs this in context to show Request/View Certificate Button.
##### Why you can't move this change to `philu_overrides`?
This is only passing a single variable in context.
##### Link of the ticket?
No ticket has been created for this. It was an issue reported by QA while testing edX upgrade(ironwood)
##### Link of the PR?
[Fix Request and Generate User Certificate Issue](https://github.com/philanthropy-u/edx-platform/pull/1170/)
*****


## Title: Update redirection url
update redirection urls to philu account setting which is 'update_account_settings'
##### Why this core change is inevitable?
Becuase edX is redirecting a user to its own settings, we've to redirect the user to philu's settings
##### Why you can't move this change to `philu_overrides`?
Just a line change if we will take the whole view in overrides still there would be two core changes one for import and other for the usage of that import.
##### Link of the ticket?
[LP-1523](https://philanthropyu.atlassian.net/browse/LP-1523)
##### Link of the PR?
[PR](https://philanthropyu.atlassian.net/browse/LP-XXXX)
*****

## Title: Make a task for enrollment in pending courses
We had made a task for enrollment in pending courses in our ficus code, but ironwood implemented this code directly in `common/djangoapps/studnet/models.py`'s method `user_post_save_callback(663 to 679)` so we moved this code in `philu_overrides` and made a task. Imported this task in the core file and used it with delay.
##### Why this core change is inevitable?
Because this task was made during registration optimization story of Philu, so in ironwood, we've to retain it. 
##### Why you can't move this change to `philu_overrides`?
This change is in `philu_overrides` but we have to use the code in overrides in core so in core there is just an import and use of this import.
##### Link of the ticket?
[LP-1514](https://philanthropyu.atlassian.net/browse/LP-1514)
##### Link of the PR?
[PR](https://github.com/philanthropy-u/edx-platform/pull/1117)
*****

## edx-opaque-keys version issue

We need to restrict version for edx-opaque-keys to resolve this issue

* **/Philu/edx-platform/requirements/edx/paver.in (13)**
`
edx-opaque-keys==0.4.4              # Create and introspect course and xblock identities
`

> Exception:
> Traceback (most recent call last):
>   File "/edx/app/edxapp/venvs/edxapp/local/lib/python2.7/site-packages/pip/basecommand.py", line 215, in main
>     status = self.run(options, args)
>   File "/edx/app/edxapp/venvs/edxapp/local/lib/python2.7/site-packages/pip/commands/install.py", line 335, in run
>     wb.build(autobuilding=True)
>   File "/edx/app/edxapp/venvs/edxapp/local/lib/python2.7/site-packages/pip/wheel.py", line 749, in build
>     self.requirement_set.prepare_files(self.finder)
>   File "/edx/app/edxapp/venvs/edxapp/local/lib/python2.7/site-packages/pip/req/req_set.py", line 380, in prepare_files
>     ignore_dependencies=self.ignore_dependencies))
>   File "/edx/app/edxapp/venvs/edxapp/local/lib/python2.7/site-packages/pip/req/req_set.py", line 521, in _prepare_file
>     req_to_install.check_if_exists()
>   File "/edx/app/edxapp/venvs/edxapp/local/lib/python2.7/site-packages/pip/req/req_install.py", line 1036, in check_if_exists
>     self.req.name
>   File "/edx/app/edxapp/venvs/edxapp/local/lib/python2.7/site-packages/pip/_vendor/pkg_resources/__init__.py", line 558, in get_distribution
>     dist = get_provider(dist)
>   File "/edx/app/edxapp/venvs/edxapp/local/lib/python2.7/site-packages/pip/_vendor/pkg_resources/__init__.py", line 432, in get_provider
>     return working_set.find(moduleOrReq) or require(str(moduleOrReq))[0]
>   File "/edx/app/edxapp/venvs/edxapp/local/lib/python2.7/site-packages/pip/_vendor/pkg_resources/__init__.py", line 968, in require
>     needed = self.resolve(parse_requirements(requirements))
>   File "/edx/app/edxapp/venvs/edxapp/local/lib/python2.7/site-packages/pip/_vendor/pkg_resources/__init__.py", line 859, in resolve
>     raise VersionConflict(dist, req).with_context(dependent_req)
> ContextualVersionConflict: (edx-opaque-keys 1.0.1 (/edx/app/edxapp/venvs/edxapp/lib/python2.7/site-packages), Requirement.parse('edx-opaque-keys<1.0.0,>=0.4.0'), set(['XModule']))

## Removed all fields from `REGISTRATION_FIELD_ORDER`

Philu is not following this order on registration page, That's why all fields from `REGISTRATION_FIELD_ORDER` has been removed. 

* **lms/envs/common.py**

https://github.com/philanthropy-u/edx-platform/pull/1054

## Add placeholders in RegistrationFormFactory fields

Philu is using placeholders on registration page fields email, name, username, password, first_name, last_name in ficus, And we don't need to change front end behavior in ironwood for Philu. That's why we added placeholders to fields and also changed `_add_honor_code_field ` method code accordingly for this purpose.

* **openedx/core/djangoapps/user_api/api.py**

https://github.com/philanthropy-u/edx-platform/pull/1060


## Title: Change LMS_BASE and CMS_BASE urls
We have changed LMS_BASE and CMS_BASE urls to `local.philanthropyu.org:18000`and `local.philanthropyu.org:18010` respectively.
- cms/envs/devstack_docker.py
- lms/envs/devstack_docker.py
##### Why you can't move this change to `philu_overrides`?
These are settings used to run lms and cms server. So it can't be moved to `philu_overrides`
##### Link of the ticket?
[LP-1555](https://philanthropyu.atlassian.net/browse/LP-1555)
##### Link of the PR?
[PR](https://github.com/philanthropy-u/edx-platform/pull/1130)
*****


## Title: Change import `CommerceConfiguration`
We changed this import to resolve import error.
- lms/djangoapps/commerce/utils.py

##### Why you can't move this change to `philu_overrides`?
This is just a import change to resolve import error.
##### Link of the ticket?
[LP-1555](https://philanthropyu.atlassian.net/browse/LP-1555)
##### Link of the PR?
[PR](https://github.com/philanthropy-u/edx-platform/pull/1130)
*****

## Using CMS user activation view for LMS on ironwood 
- edx-platform/common/djangoapps/student/urls.py line 15 to 17

##### Why this core change is inevitable?
Ironwood has introduced new flow for LMS user activation, though kept old (Ficus) flow for CMS.
In order to use old activation flow, for consistency, we need to use view specific to studio, hence updated view for `activate` url.

##### Link of the PR?
[PR-1216](https://github.com/philanthropy-u/edx-platform/pull/1216)

 
*****
## Pytest fitxture added in root conftest.py file
A pytest fitxture `mute_signals` is added in root conftest.py file so that it can be used explicitly in Philu tests where required.
- /conftest.py (31 - 58)
##### Why this core change is inevitable? Why you can't move this change to `philu_overrides`?
The best place for fixtures which you want to use in any philu app is conftest.py file at root.
##### Link of the ticket?
[LP-2303](https://philanthropyu.atlassian.net/browse/LP-2303)
##### Link of the PR?
[PR](https://github.com/philanthropy-u/edx-platform/pull/1754)

*****
## Github actions and its script files added in folders on the root
- Added yml files for actions in `.github/workflows/` at root of the project
- Added script files in `philu_actions/scripts/` at root of the project
##### Why this core change is inevitable? Why you can't move this change to `philu_overrides`?
These files are required, `.github/workflows/` cannot be moved anywhere else.
##### Link of the ticket?
[LP-2382](https://philanthropyu.atlassian.net/browse/LP-2382)
##### Link of the PR?
[PR](https://github.com/philanthropy-u/edx-platform/pull/1799)
*****

[LP-2452](https://philanthropyu.atlassian.net/browse/LP-2452)

Because of the bug in the `award_program_certificates` task, we have to make few core changes in the below mentioned files.

1. openedx/core/djangoapps/certificates/api.py
2. openedx/core/djangoapps/programs/utils.py

**What you have changed.**

1. Added logging to log details for the `award_program_certificates` celery task.
2. Made few core changes to fix the issue.

[Here](https://github.com/philanthropy-u/edx-platform/pull/1892) is the PR under which we have made these changes.
*****
[LP-2613](https://philanthropyu.atlassian.net/browse/LP-2613)

Changed `py2neo==3.1.2` to `-e git+https://github.com/technige/py2neo.git@py2neo-3.1.2#egg=py2neo==3.1.2` in all edx requrement files

**What you have changed**

This change cannot be averted. Using `py2neo==3.1.2` breaks edx setup specially pipelines. See context of [LP-2613](https://philanthropyu.atlassian.net/browse/LP-2613) for detail.
*****