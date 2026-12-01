### API acceptance tests for Optimizely Agent

Acceptance tests run against a real Optimizely project, using REST API calls.
The project lives on app.optimzely.com and is maintained by the Feature Experimentation team at Optimizely.

First, do everything from the agent's root directory.

Python 3.10 or greater is required (CI uses 3.12).
It is recommended to set up a python virtual environment.  
Activate virtual environment.  
Install requirements `pip install -r tests/acceptance/requirements.txt`

Run tests  
`MYHOST="http://localhost:8080" make test-acceptance`

You can point `MYHOST` to any URL where agent service is located.

Tests contain a few tests that don't support user profile service. Those tests are intended to be used
by Optimizely at a different place and are therefore excluded from the main test run.
