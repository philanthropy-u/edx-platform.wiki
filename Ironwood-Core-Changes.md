# Changes made in edX core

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