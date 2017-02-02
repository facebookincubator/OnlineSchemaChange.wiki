All kinds of input to this project are welcomed. You can help improving `OSC` by:
* Submit feature requests
* Submit bug reports
* Submit patches
* Submit hook code samples 

If you want to have a deep conversation, join us on this slack channel: https://onlineschemachange.slack.com/

# Submit bug reports

If you find OSC fails to run a schema change for you, feel free to fire a bug report. We encourage you to provide as much as information as possible. Below are the details that will help us investigate and reproduce the issue:

* MySQL Version, Python Version
* MySQL Running configure if relavant
* Original schema and desired schema (subs out sensitive informations if necessary)
* `osc_cli` options used 
* Log output from the failed `osc_cli` attempt 

If you could provide an integration test case that can reproduce the issue, that's even greater. This way we can make sure the patch actually fix the reported issue. See  for [[Write an Integration Test Case|Write-an-Integration-Test-Case]]
more detail

# Submit patches

Any code changes for adding features or fixing bugs, we suggest having both unittest case and integration test cases implemented and log outputs reflecting that the changes involved have been tested and works in the pull request. 

Unit tests should be put under `osc/tests` with proper naming. 
Integration tests should be put under `osc/tests/integration`

# Submit feature request

If you find some feature is missing from `osc_cli` which prevent you from putting it into your production environment. Feel free to submit a feature request. Please check known [[Limitation|Limitation]] and existing requests first before firing one.