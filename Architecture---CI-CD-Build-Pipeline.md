Copyright (c) Data Protection Mapping Project. All rights reserved.
Licensed under the MIT License.

## Architecture

### Build pipeline
  Git: https://github.com/microsoft/data-protection-mapping-project

  CI/CD: https://dev.azure.com/PRAOps/Standards%20and%20Regulations%20Mapping

  The CI/CD is triggered by a push to branches:
  * master
  * dev
  * data-preview

  The CI/CD pipeline:
  1. Pulls latest branch source.
  1. Converts Xlsx file to a json file for app consumption.
  1. Builds the production Angular web app.
  1. Publishes the built files to an Azure WebApp.