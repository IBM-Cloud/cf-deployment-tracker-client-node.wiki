### Overview
* The [Deployment Tracker Service](https://github.com/IBM-Bluemix/cf-deployment-tracker-service) is discontinued and will be shut down in 2018.
* Follow the steps below to migrate to the new  [metrics collector service](https://github.com/IBM/metrics-collector-service).
  > Deployment statistics that were collected by the Deployment Tracker Service will not be migrated.

### Migration steps
* Remove the deployment tracker Node.js client dependency from your application
  * Remove the call to `require("cf-deployment-tracker-client").track();`
  * Remove the `cf-deployment-tracker-client` dependency in `package.json`
* Add the [metrics tracker Node.js client](https://github.com/IBM/metrics-collector-client-node) dependency to your application
  * Add the metrics-tracker-client dependency to your `package.json`
    ```
     npm install metrics-tracker-client --save
    ```
  * Add the tracking code to your application
    ```
    require("metrics-tracker-client").track();
    ```
  * Create a `repository.yaml` file in your project's root directory (refer to the [readme](https://github.com/IBM/metrics-collector-client-node/blob/master/README.md) for details and an example)
    ```
    id: <add_your_github_repository_url>
    runtimes: 
     - Cloud Foundry
    services: 
     - <utilized_IBM_Cloud_service_1>
     - <utilized_IBM_Cloud_service_2>
    event_id: web
    event_organizer: dev-journeys
    language: nodejs
    ```
 * Update your Deployment badge URLs and "Deploy to IBM Cloud" button URLs in your `README.md`
   * Deploy your application to IBM Cloud
   * Open https://metrics-tracker.mybluemix.net/stats and log in (access is restricted to IBM employees)
   * Locate your repository entry
   * Open the repository details page and note the new button/badge URLs
   * Update your existing `README.md` and other collateral with the designated URL/markdown code 
  