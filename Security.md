### Security Considerations

#### How did you protect the Fastway API key from being exposed publicly?
* Using environment variables.
* Not commiting to source control.
#### How did you validate and sanitize user input?
* Try to validate as much as possible on the frontend.
* Creating a request builder that can sanitize all requests.
#### What potential security risks exist in an application like this?
* DDoS, which could impact the underlaying APIs.
#### How would you prevent:
* API abuse
* Automated spam submissions
* Injection attacks