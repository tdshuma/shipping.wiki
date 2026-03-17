### Error Handling & Logging
#### How did you implement error handling in your application?
* By making use of the try/catch block, most of my code is expected to behave the way I coded.

#### How would you implement centralized error logging?
* By extending a logging system and tracking all the `catch` executions.

#### How would you monitor API failures in a production environment?
* By adding Grafana or Prometheus.

#### How would you alert administrators if the Fastway API was unavailable?
* In the backend, by listerning to failing APIs I can automatically send an email or call another API to notify administrators of failing APIs.