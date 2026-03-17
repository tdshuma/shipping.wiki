### Testing Strategy
#### 20. What testing approach would you take for this system?
* Unit testing and a bit of TDD.
#### 21. How would you test API integrations without calling the real API?
* By mocking the HTTP Client, see under test folder.
#### 22. Provide at least one example of how you would unit test part of this application.
* Unit tests are good when doing TDD.
* Models are also good with unit testing, checking if data can convert to/from json.