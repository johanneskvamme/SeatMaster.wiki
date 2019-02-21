# Testplan  
Every feature should be tested before the user story is to be considered done.  
This is to decrease the possibility that later work breaks anything.  
To ensure that enough feature is being tested while also allowing a decent feature development speed, a set percentage of test coverage is set:  
**Backend**: 75%  
**Frontend**: 55%

# Backend
Backend is tested with `pytest`
This includes unit tests and integration tests.

### Structure  
Integration tests are located in the integration-tests folder.  
Integration tests are class based with the pre-shipped `Unittest` to keep testing database alive between tests.  
  
Unit tests are located in the \_\_tests\_\_ folder in subfolders after what they are.  
Unit tests are function based and uses `pytest` fixtures to have a minimal app test-client or db access.   

### Running tests
Install requirements:  
`pip install -r requirements.txt`  
  
To run tests, execute  
`python -m pytest`  
in the backend folder.  
  
To run tests and see coverage report, execute  
`python -m pytest --cov`  
in the backend folder.  
  
### Coverage  
**75**  
This denotes that the total coverage of the backend should be at 75%.  
The thought behind this percentage is that this allows some part of the code to be considered done even if poorly tested, if the situation demands it, while still ensuring a very high coverage which guarantees fewer mistakes.

# Frontend  
Frontend is tested with `jest` and `cypress`.  
  
### Structure  
End-to-end tests are located in the cypress folder.  
  
Unit tests are located inside the \_\_tests\_\_ folder.
  
### Running tests  
Install requirements:  
`npm install`  
  
To run unit tests, execute  
`npm run test`  
  
To run end-to-end tests, execute  
`npm run e2e`  
  
To run unit tests and see coverage report, execute  
`npm run test -- --coverage`  
  
### Coverage  
**55%**
This denoted that every file that a component consists of is have a test percentage of higher than 55.  
The thought behind this exact percentage is that a snapshot test of the entire component gives each file a 55% coverage. Thus, we decided that we should test just a bit more than that to be certain that a fair share is tested.  