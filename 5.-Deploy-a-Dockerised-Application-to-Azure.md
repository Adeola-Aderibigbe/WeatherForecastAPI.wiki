## What is Azure Container Registry?
This allows user to build, store and manage container images for all types of containers deployment.

### Push Images to Container Registry
- Create a container registry
  - Subscription: your subscription
  - Resource group: any resource group
  - Registry name: any name of your choice
  - Location: Central Us
  - Use availability zones: leave empty
  - Pricing plan: Use any pricing of your choice

Review and create the resource.
> **Note**
> Azure CLI command tools are needed to run this command

- Login to the container registry
  #### Usage
  ```
    az acr login -n {container_registry}
    
    docker login {container_registry}
  ```
  #### Login using acr command tools
   ```
    az acr login -n adedocker
   ```
  #### Login using docker command tools
  ```
  az acr login -n adedocker
  ```
  #### Result
  ```
  Login Succeeded
  ```
- Tag the docker image to create an alias of the image

  #### Usage
  ```
    docker tag {image_name} {container_registry}/{default-repo-folder-name}/{image_name}
  ```
  #### Tag weather forecast image
  ```
   docker tag weatherforecast_image adedocker.azurecr.io/weatherforecastapi
  ```
  #### Tag weather forecast sql image
  ```
   docker tag weatherforecastsql_image adedocker.azurecr.io/weatherforecastsqlapi
  ```
 - Push docker images to the container registry

   #### Usage
   ``` 
    docker push {container_registry}/{default-repo-folder-name}/{image_name}
   ```
   #### Push weather forecast image to container registry
   ```
   docker push adedocker.azurecr.io/weatherforecastapi
   ```
   #### Push weather forecast sql image to container registry
   ```
   docker push adedocker.azurecr.io/weatherforecastsqlapi
   ```

### Deploy Weather Forecast API Image to Azure App Service
- Create app service
  - #### Project Details
     - Subscription: your subscription
     - Resource group: any resource group
     - Name: name_of_web_app
     - Publish: Docker Container
     - Operating System: Linux
     - Region: East US
     - Linux plan: Plan name
     - Pricing plan: Free F1
  - #### Docker
     - Options: Single Container
     - Image Source: Azure Container Registry
     - Registry: registry_name
     - Image: Image name
     - Tag: image tag


Review and create the resource.
Your application should look like this once it has been deployed 

![WeatherForecastAPI](https://github.com/Adeola-Aderibigbe/WeatherForecastAPI/assets/115571361/0b187adf-2d09-416a-b949-2cc96b84feac)


### Deploy Weather Forecast SQL API Image to Azure App Service
 - Create app service
   - #### Project Details
     - Subscription: your subscription
     - Resource group: any resource group
     - Name: name_of_web_app
     - Publish: Docker Container
     - Operating System: Linux
     - Region: East US
     - Linux plan: Plan name
     - Pricing plan: Free F1
   - #### Docker
     - Options: Single Container
     - Image Source: Azure Container Registry
     - Registry: registry_name
     - Image: Image name
     - Tag: image tag

Review and create the resource.

  - Set up the remote SQL connection string in the application configuration. Make sure to use the same key as in your application.
    ```
      {
        "name": "Connection_string_Key",
        "value": "connection_string_Value",
        "type": "SQLAzure",
        "slotSetting": false
       }
    ```
Your application should look like this once it has been deployed.

![WeatherForecastSQLAPI](https://github.com/Adeola-Aderibigbe/WeatherForecastAPI/assets/115571361/742a0a6d-4169-43d4-98e5-1bfa6e28ddc6)
