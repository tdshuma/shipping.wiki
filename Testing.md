### Testing Strategy
#### What testing approach would you take for this system?
* Unit testing and a bit of TDD.
#### How would you test API integrations without calling the real API?
* By mocking the HTTP Client, see under test folder.
#### Provide at least one example of how you would unit test part of this application.
* Unit tests are good when doing TDD.
* Models are also good with unit testing, checking if data can convert to/from json.