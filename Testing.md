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
