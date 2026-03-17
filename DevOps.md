### Deployment & DevOps
#### How would you deploy this application to a production server?
* Since it runs on Docker, I would use docker.
* Because it does not depend on any special config, we can host on any cPanel package.
#### What environment variables would you configure?
* API Key :)
#### How would you implement CI/CD for this project?
* The project has unit tests, I can use pipelines to run tests before merging or making any deployments.
#### How would you monitor the application once live?
* Adding analytics to monitor usage.
* Any failures can be monitored using Grafana or Prometheus.