### Prerequisites
* This repo, cloned into a dev environment as Labs5:
```bash
cd ~
git clone https://github.com/qa-tech-training/BOAQAAIP_DAY5_LABS.git Labs5
```

### Lab PY09 - Fundamentals of Testing Python Applications

#### Objective
Implement automated test suites for Python code

#### Outcomes
By the end of this lab, you will have:
* Implemented documentation testing using doctest
* Implemented unit tests using unittest and pytest
* Implemented _patching_ of functions

#### High-Level Steps

#### Detailed Steps
1. Switch directory into PY09:
```bash
cd ~/Labs5/PY09
```
and expand this directory in the VSCode file explorer.  

2. Inintialise a new virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate
```
3. Review the starting point - this builds upon the solution to lab PY03, and adds two extra functions
4. We will implement several key testing strategies in this lab, the first being _documentation testing_. As we have already seen, documenting python code using docstrings and type hints is quite easy. It is essential, however, to ensure that said documentation remains up-to-date.
5. Review the docstring for the calculate_total function again. Note the following sections:
```
    >>> calculate_total(100, 20)
    120.0
    >>> calculate_total(10, 50)
    15.0
```
These are usage examples which will be included in any generated documentation. Documentation testing ensures that these usage examples work and give the expected result. 

6. Add the following to *test_calculator.py*:
```python
import calculator
import doctest

def test_docs():
    doctest.testmod(calculator)

if __name__ == '__main__':
    test_docs()
```
7. Execute the test script:
```bash
./test_calculator.py
```
Expect no output - by default, doctest takes the approach of 'no news is good news'.

8. Doctest can be made more chatty by adding the `-v` (verbose) flag:
```bash
./test_calculator.py -v
```
9. Things to try before moving on:
   * Change the usage examples in the existing docstring, and observe the resulting failure
   * Add a docstring, with usage examples, for the calculate_original() function, and re-run the test script

##### Implementing Unit Tests
Whilst documentation testing is a good form of _sanity testing_, it tests the correctness of our documentation moreso than testing that our code conforms to requirements. For this, we need additional forms of _functional testing_. The simplest form of testing is _unit testing_.

10. In your test_calculator script, add the following in addition to the existing content:
```python
import unittest
class TestVatCalc(unittest.TestCase):
    def test_calculate_total(self):
        self.assertEqual(calculator.calculate_total(200, 20), 240.0)
```
and add the following to the if-name-main block:
```python
unittest.main()
```
The built-in unittest library provides a base class for test cases. Any class inheriting from this base class will have all methods prefixed with `test_` collected and executed by unittest.main. 

11. Execute the test script again, and observe the additional test output:
```bash
./test_calculator.py # omitting the -v flag will suppress doctest output and make unittest output more obvious.
```
12. Things to try before moving on:
    * Add additional test cases for the calculate_total function to the existing test class
    * Add another test class with test cases for the calculate_original function

##### Introducing PyTest
Whilst the builtin unittest library provides everything necessary to implement unit testing for your code, it does require the boilerplate of creating test case classes. It also does not provide many options for exporting detailed test results. To improve the testing experience, the PyTest library was created as a general test orchestrator.

13. Install pytest and pytest-cov into your venv:
```bash
venv/bin/pip3 install -r requirements.txt # these packages have been provided as a requirements file for convenience
```
14. Add the following to your test script:
```python
def test_vat_calc_calculate_total():
    assert calculator.calculate_total(30, 15) == 34.5
    assert calculator.calculate_total(75, 50) == 112.5
```
15. Use pytest to collect and execute the tests in the test script:
```bash
venv/bin/python3 -m pytest
```
Observe that pytest gives a much more helpful breakdown of the test results. Pytest can also optionally report on _coverage_ - i.e. the percentage of the code which has been tested. 

16. Re-run pytest with coverage reporting enabled for the calculator module:
```bash
venv/bin/python3 -m pytest --cov=calculator
```
17. On the topic of coverage, pytest can also export coverage reports in a variety of formats. Export the coverage for your tests as an HTML document:
```bash
venv/bin/python3 -m pytest --cov=calculator --cov-report=html
```
Review the coverage report by opening htmlcov/index in a browser.

18. Things to try before moving on:
    * Refactor your existing tests to be defined as pytest functions, without test classes
    * Experiment with other available coverage report output formats (xml, json and markdown might be good examples)

##### Mocking External Dependencies
As the name suggests, the point of a unit test is to test a single unit of code (i.e. a function) in isolation. A way is needed, therefore, to _mock_ external dependencies (inputs or sources of data) during unit tests to isolate the logic of just the function under test. 

19. In `calculator.py`, review the second of the two extra functions, `calc_input_vat`. This function takes in user input, and therefore has an external dependency on the user.  

We can break this dependency during testing by _patching_ the input function to return a specific string. Thus for each test we can have a predictable input that we can make assertions against, without requiring a user to submit that input.

20. Add the following to the test script:
```python
from unittest.mock import patch

def test_calc_input():
    with patch('calculator.input') as inp:
        inp.return_value = "100@20"
        assert calculator.calc_input_vat() == 120.0
```
21. Re-run your tests with pytest.
22. Things to try before moving on:
    * Add additional test cases for different patched inputs
    * Add a test to confirm that the calc_input_vat function raises a ValueError exception if it cannot parse the input values as ints (hint: look into the usage of the `pytest.raises()` function)

#### Optional Stretch Tasks
* Write unit tests for the `validate_pod()` function from lab PY04. Aim for as close to 100% coverage as possible

### Lab PY10 - Performance Benchmarking With Timeit

#### Objective
Profile the performance of Python scripts with timeit

#### Outcomes
By the end of this lab, you will have:
* Used timeit to implement performance benchmarking
* Quantitatively compared the execution time of sync vs async code

#### High-Level Steps
* Benchmark a single execution of synchronous code
* Determine average execution time
* Comparative benchmark of sync vs async code

#### Detailed Steps
1. This lab requires the sample API from day 2. Ensure that it is running:
```bash
cd ~/Labs2/PY05
docker compose -f compose.yml up -d --build
```
2. Switch into the lab directory and populate the sample data:
```bash
cd ~/Labs5/PY10
python3 -m venv venv
venv/bin/pip3 install -r requirements.txt
./populate_data.py
```
Review the starting point - it is essentially the same sync/async code we worked with in lab PY07

3. We will use the `timeit` library to profile the performance of our code. Performance profiling is a common form of _non-functional_ testing - code that works but is slow is still, generally, considered bad code.

4. Add the following to `benchmark.py`:
```python
import timeit

def test_sync():
    result = timeit.timeit('sync.main()', setup='import sync_client as sync', number=1)
    return result

if __name__ == '__main__':
    time_sync = test_sync()
    print(f"Execution time (synchronous): {time_sync}")
```
You should see a result of approx. 10 seconds.

5. Here we have used the timeit method, with one execution, to execute the sync code exactly once and return the execution time. In reality, we would want a proper benchmark to include multiple executions, to allow us to determine an average execution time.

6. Amend the benchmark code to use the `timeit.repeat()` method to run a total of 25 executions, and return the average execution time. Try this yourself, and see solution below _if needed_.  


##### Solution - Multiple Executions
The `timeit.repeat()` method offers a reliable way to run multiple executions, in batches, repeating the setup for each batch - this ensures that if the setup code itself is time-consuming we are able to factor it in without skewing the performance profile. Using `timeit.repeat()`, our benchmark code should now look like:
```python
#! venv/bin/python3
import timeit

def test_sync():
    results = timeit.repeat('sync.main()', setup='import sync_client as sync', repeat=5, number=5)
    avg_sync_time = sum(results) / 25
    return avg_sync_time

if __name__ == '__main__':
    avg_time_sync = test_sync()
    print(f"Execution time (synchronous): {avg_time_sync}")
```

#### Comparing Sync and Async Code
7. When introducing async code in lab PY07, we qualitatively compared the performance of the sync and async client code. We can now make that comparison quantitative. Add another function to your benchmark script, `test_async()`, which uses `timeit.repeat()` to run 25 executions of the async code:  

```python
def test_async():
    results = timeit.repeat('asyncio.run(asyn.main())', setup='import async_client as asyn\nimport asyncio', repeat=5, number=5)
    avg_async_time = sum(results) / 25
    return avg_async_time
```

8. Add code to the if-name-main block to call your `test_async()` function and output the result:
```python
if __name__ == '__main__':
    avg_time_sync = test_sync()
    avg_time_async = test_async()
    print(f"Average execution time (synchronous): {avg_time_sync}")
    print(f"Average execution time (asynchronous): {avg_time_async}")
```

9. Re-run your benchmark and compare the performance of the sync and async implementations.

#### Optional Stretch Tasks
* Benchmark your `validate_pod()` function from lab PY04

### Lab PY11 - Custom Ansible Module Development

#### Objective
Develop, document, test, install and use a custom Ansible module which interacts with a RESTful API

#### Outcomes
By the end of this lab, you will have:
* Developed a custom ansible module
* Added documentation to your module
* Implemented unit testing for your module
* Installed and used your module in a playbook

#### High-Level Steps
* Set up Ansible dev environment
* Develop module code
* Implement unit tests
* Document your module
* Deploy the sample API
* Use your module in a playbook

#### Detailed Steps
##### Setting Up the Dev Environment
1. This lab will require, amongst other things, the ansible test utility to execute tests against our code. This is not included when ansible is installed via apt, as we have done. We will need to instead set up a venv with ansible installed:
```bash
cd ~
python3 -m venv ansible-venv
ansible-venv/bin/pip3 install ansible pytest pytest-cov pytest-xdist requests
alias "ansible-test"="/home/qa/ansible-venv/bin/python3 -m ansible test"
echo !! | tee -a ~/.bashrc
```

2. We will also need a very particular file structure for our module development activities:
```bash
mkdir -p ~/ansible_collections/custom
cd ~/ansible_collections
ansible-galaxy collection init custom.bankx
mkdir custom/bankx/plugins/modules
mkdir -p custom/bankx/tests/unit
```

3. Open the `ansible_collections/custom/bankx` directory in VSCode, as this is where we will do most of our work.

##### Develop the Custom Module
4. Create a new file in `plugins/modules` called _sandbox.py_, and add the following:
```python
#!/usr/bin/python
# -*- coding: utf-8 -*-

from ansible.module_utils.basic import AnsibleModule
import re
import requests
from uuid import uuid4

class APIClient():
    def __init__(self, module):
        self.module = module
        self.base_url = module.params['api_endpoint']
        self.token = module.params['api_token']
    
    def make_request(self, uri_path, method, data=None):
        headers = {
            "Authorization": f"Bearer {self.token}",
            "Content-Type": "application/json",
            "If-Match": self.module.params.get("resource_version", "")
        }

        data = dict(
            name = self.module.params['name'],
            owner_email = self.module.params['owner_email'],
            size = self.module.params["size"],
            ttl_days = self.module.params["ttl_days"],
            allowed_cidrs = self.module.params["allowed_cidrs"],
            id = str(uuid4())
        )    

        url = self.base_url + ('' if uri_path.startswith('/') else '/') + uri_path
        try:
            if method == "PATCH":
                response = requests.patch(url, json=data, headers=headers)
            elif method == "POST":
                response = requests.post(url, json=data, headers=headers)
            elif method == "DELETE":
                response = requests.delete(url, json=data, headers=headers)
            elif method == "GET":
                response = requests.get(url, json=data, headers=headers)
        except Exception as e:
            self.module.fail_json(
                msg=str(e)
            )

        if response.status_code and response.status_code >= 400:
            self.module.fail_json(msg="API failure", **response.json())

        return response.json(), response.status_code

def main():
    module_args = dict(
        api_endpoint = dict(type=str, required=True),
        api_token = dict(type=str, required=True),
        name = dict(type=str, required=True), 
        owner_email = dict(type=str, required=True),
        size = dict(type=str, required=True),
        ttl_days = dict(type=int, required=True),
        allowed_cidrs = dict(type=list[str], required=True),
        resource_version = dict(type=str, required=False),
        state = dict(type=str, required=True, choices=['present', 'absent']),
        sandbox_id = dict(type=str, required=False)
    )
    
    module = AnsibleModule(
        argument_spec=module_args,
        supports_check_mode=False
    )

    client = APIClient(module)

    result = dict(
        changed=False,
        original_message='',
        message=''
    )

    if module.params.get("state") == "present":
        _id = module.params.get("sandbox_id", "")
        if _id:
            response, code = client.make_request(f"/v1/sandboxes/{_id}", "PATCH")
        else:
            response, code = client.make_request("/v1/sandboxes", "POST")
        if code == 200:
            result["msg"] = "Sandbox configuration already up-to-date"
            result["original_message"] = response
            module.exit_json(**result)
        elif code == 202:
            _id = response.get("sandbox_id")
            ops, code = client.make_request(f"/v1/operations/{_id}", "GET")
            result["changed"] = True
            result["original_message"] = response
            result["msg"] = ops
            module.exit_json(**result)

    if module.params.get("state") == "absent":
        _id = module.params.get("sandbox_id", "")
        response, code = client.make_request(f"/v1/sandboxes/{_id}", "DELETE")
        if code == 200:
            result["msg"] = "Sandbox already deleted"
            result["original_message"] = response
            module.exit_json(**result)
        elif code == 202:
            result["changed"] = True
            result["original_message"] = response
            result["msg"] = f"sandbox deleted"
            module.exit_json(**result)
        
def validate_input(module):
    email = module.params["email"]
    valid_email = re.compile("^[a-zA-Z0-9._-]+@[a-zA-Z0-9_.-]+.[a-z]{2,3}$")
    valid_cidr = re.compile("^[0-9]{1,3}.[0-9]{1,3}.[0-9]{1,3}.[0-9]{1,3}/[0-9]{1,2}$")
    if not valid_email.match(email):
        module.fail_json(
            msg="Provided email does not match regular expression ^[a-zA-Z0-9._-]+@[a-zA-Z0-9_.-]+.[a-z]{2,3}$"
        )
    if not 0 < module.params['ttl_days'] <= 30:
        module.fail_json(
            msg="ttl_days must be between 1 and 30"
        )
    for cidr in module.params['allowed_cidrs']:
        if not valid_cidr.match(cidr):
            module.fail_json(
                msg=f"invalid cidr range in allowed_cidrs: {cidr}"
            )

if __name__ == '__main__':
    main()
```
This is quite a lengthy bit of code, but there are really only three main parts:
```python
class APIClient():
    ...
```
the `APIClient` class is a utility class which is handling marshalling the provided object spec into a JSON object and making a request to the API server.  

```python
def main():
    ...
```
the `main` function is where our Ansible-module specific logic lives. This is defining the schema of the arguments for this module, initialising the module and API client, and using the API client to make the necessary requests to the API.  

```python
def validate_input(module):
    ...
```
The `validate_input` function is an optional helper function which is being used to ensure that the ansible module will impose restrictions on its' parameters that match those enforced on the API side by the API server itself. Make sure to read the code and understand the logic as fully as possible before moving on.

##### Testing the Module
5. Now that you have the module code, it is time to implement some tests. Create a new file in the `tests/unit` directory, called `test_sandbox.py`, and add the following:
```python
import plugins.modules.sandbox
from unittest.mock import MagicMock, patch

def test_api_post():
    mock_module = MagicMock()
    mock_module.params = {
        "api_endpoint": "http://localhost:8000",
        "api_token": "foobarbaz",
        "name": "foo",
        "owner_email": "bar@baz.com",
        "size": "small",
        "ttl_days": 30,
        "allowed_cidrs": ["0.0.0.0/0"]
    }

    def mock_post(url, json, headers):
        response = MagicMock()
        response.status_code=202
        response.json.return_value=json
        return response

    with patch('plugins.modules.sandbox.requests') as requests:
        requests.post = mock_post
        client = plugins.modules.sandbox.APIClient(mock_module)
        response = client.make_request("/sandboxes", "POST") 
        assert response[1] == 202
        assert response[0]["name"] == "foo"
        assert response[0]["id"]
```
let us again break this code down. We first import the sandbox module we just created, as well as some key utilities from unittest - patch, which we have already seen, and MagicMock, a base class for creating mock objects.  

We then create a MagicMock object for the module that needs to be passed to the API client, setting a params field holding a dictionary with some sample data in. We also define a function which simulates the behaviour of a post request, returning a mock object with a status code and whatever JSON was passed to the function.  

Finally, we patch the requests module, replacing requests.post with our own mock function. We then initialise an API client, call the make_request function with the POST method, and make the following assertions:
  * we received a 202 ACCEPTED status code
  * The returned JSON has the name that we supplied in our dummy data
  * The returned JSON has a non-empty ID

6. Run the test:
```bash
cd ~/ansible_collections/custom/bankx
ansible-test units
```
You should see successful test execution.

7. Now that you have this example to refer to, try to implement additional test cases for other request methods, and for the `validate_input` function.

##### Document the Module
8. To add documentation to our module, we add a documentation string to the sandbox.py file. The format is a little different to the docstrings we have seen previously, so that it can be parsed by `ansible-doc`.

9. Add the following near the start of the `sandbox.py` file:
```python
DOCUMENTATION = r'''
module: custom.bankx.sandbox
description: provision development sandboxes via the internal sanbox api
parameters:
  api-endpoint: 
    type: string
    description: the host + port of the API server
  api-token: 
    type: string
    description: bearer token for the API server 
'''
```
complete the documentation for the remaining parameters - refer to the schema defined in `main()` if you need.

##### Install the module
10. We can install the module, making it globally available to ansible, using the `ansible-galaxy` utility:
```bash
cd ~/ansible_collections/custom/bankx
ansible-galaxy collection install .
```

11. Once the module is installed, review the documentation you created:
```bash
ansible-doc custom.bankx.sandbox
```

##### Deploy the API
12. Switch into the PY11 directory, which has the source files for the sample API. Add a tokens file, valid_tokens.json, with the following contents:
```json
[
    {"token": "byy27wsb0gjeodps2kd0re9d.71j0gx1", "scopes": ["sandboxes:list"]}, 
    {"token": "q6zn6o28056ia3hfesl0j4be7p16wcgw", "scopes": ["sandboxes:list", "sandboxes:create", "operations:list"]}, 
    {"token": "0r61bm74t1jiymxnq3qqf2pwvplkj13a", "scopes": ["sandboxes:list", "sandboxes:create", "sandboxes:delete", "operations:list"]},
    {"token": "ro5b64n4kehaurbuofkfbmnrhvxn0.yk", "scopes": ["sandboxes:list"]},
    {"token": "mpzn3oqk3ymaijybadhcssh5nf.mpri0", "scopes": ["sandboxes:list", "operations:list"]},
    {"token": "5vgud9glj60q1xrd.uicpjru.xxr8jhd", "scopes": ["sandboxes:list", "sandboxes:create", "sandboxes:update", "sandboxes:delete", "operations:list"]},
    {"token": "9nvd5y5.jlyh1e93zmo50nk3wpynxin.", "scopes": ["sandboxes:create", "operations:list", "sandboxes:delete"]},
    {"token": "4bvnx.c02koyvujjwsn7dan.iw0ow9ej", "scopes": ["sandboxes:list", "sandboxes:update", "operations:list"]},
    {"token": "jtl.pmxmkvsrnu87m0eywx0vms4u8iv2", "scopes": ["sandboxes:list"]},
    {"token": "4ryebmgw3q0hdv1ksgr.2rb0f6dvr2j2", "scopes": ["sandboxes:list"]}
]
```

13. Deploy the API server:
```bash
docker compose -f compose.yml build
docker run -d -p 8000:8000 -v ./valid_tokens.json:/opt/app/valid_tokens.json bankx-sandbox-api:latest
```

14. Create a playbook, `playbook.yml`, which uses your new module:
```yaml
---
- name: Deploy sandbox
  hosts: localhost
  tasks:
  - name: create sandbox
    custom.bankx.sandbox:
      api_token: "5vgud9glj60q1xrd.uicpjru.xxr8jhd"
      api_endpoint: "http://127.0.0.1:8000"
      name: "team-alpha-sbx"
      owner_email: "team-alpha@bankx.com"
      size: "small"
      ttl_days: 30
      allowed_cidrs: ["0.0.0.0/0"]
      state: "present"
    register: out
  - name: dump output
    debug:
      msg: '{{ out }}'
```

15. Run the playbook:
```bash
ansible-playbook playbook.yml
```

#### Optional Stretch Tasks
* Experiment with changing the playbook configuration to verify update and delete functionality
* Create an ansible-vault to store your API token, rather than hard-coding it into the playbook
* Use terraform to provision a cloud server running the sample API, and update your playbook to talk to the remote server