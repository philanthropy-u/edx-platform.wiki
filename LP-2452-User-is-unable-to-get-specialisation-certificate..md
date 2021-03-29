[LP-2452](https://philanthropyu.atlassian.net/browse/LP-2452)

Because of the bug in the `award_program_certificates` task, we have to make few core changes in the below mentioned files.

1. openedx/core/djangoapps/certificates/api.py
2. openedx/core/djangoapps/programs/utils.py

**What you have changed.**

1. Added logging to log details for the `award_program_certificates` celery task.
2. Made few core changes to fix the issue.

[Here](https://github.com/philanthropy-u/edx-platform/pull/1892) is the PR under which we have made these changes.