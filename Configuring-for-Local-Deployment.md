## How to use this repository

This repository organizes the repositories which form the Screenforce codebase, including:
* [Disovery Service](https://github.com/revaturelabs/screenforce-discovery)
* [API Gateway](https://github.com/revaturelabs/screenforce-gateway)
* [Configuration Service](https://github.com/revaturelabs/screenforce-config)
* [Tech Screening Service](https://github.com/revaturelabs/tech-screening-service)
* [Screening Administration Service](https://github.com/revaturelabs/screening-admin-service)
* [Reporting Service](https://github.com/revaturelabs/screening-report-service)
* [Screening UI](https://github.com/revaturelabs/screening-ui)

Install the `meta` tool with npm and execute
> meta git clone https://github.com/revaturelabs/screenforce-meta.git.

This will clone each of the above repositories into its own directory within a `screenforce-meta` folder. Use `meta` commands to pull changes, switch branches or perform status checks across all Screenforce repositories.  
For detailed instructions, visit https://github.com/mateodelnorte/meta. 

## MSA setup

If you are using Spring Tool Suite or Eclipse, open the `screenforce-meta` directory as a new workspace and import the Discovery, Gateway, Config, Tech Screening, Screening Admin, and Reporting services as existing Maven projects. 

### Infrastructure Services

Create a SCREENFORCE_EUREKA_SERVER_URL environment variable and set it to `http://localhost:8761/eureka/`. 
Start the screenforce-discovery service as the service registry and confirm that it is running on port 8761. 
Start the screenforce-gateway service and confirm that it is running on port 8081 and aware of the Eureka server. 

### Business Services

Start the screening-admin, tech-screening, and screening-report services and confirm that their endpoints are accessible through the screenforce-gateway service. 
The endpoints for all of these services are documented and available for manual testing with Swagger UI. View these docs at `localhost:8081/{service url}/swagger-ui.html`. 

## UI setup

In the screening-ui folder, run `npm install` to set up environment. From your iteration lead, obtain the `aws-exports.js` file necessary for Amplify to work, as well as the user email and password of the demo user for local development. Place the `aws-export.js` file into your `src` folder. Then run `ng build` and `ng serve` and validate that the application is running on port 4200. Log in with the demo user credentials. The user has full admin access to the UI. 