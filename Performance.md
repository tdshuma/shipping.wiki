### Performance & Scalability

#### How would you reduce unnecessary API calls?
* By adding a cache layer that temporarily adds responses from common api calls.
#### What caching strategies could be applied?
* Using Lazy Loading, to check the cache first, if nothing return call API and store results for later.
#### How would your solution scale if:
* 100 users per day used it?
    * By implementing microservices, reducing server overloads.
* 10,000 users per day used it?
    * Have a load balancer that can call microservices.
#### How could this system be converted into a microservice-friendly architecture?
* By hosting the UI layer separately, each API endpoint can be used like a micro-service