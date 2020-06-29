## Architecture

### Data Structure
  The data originates from the [Xlsx file](src/assets/database.xlsx).

  The build pipeline runs the [converter.js](package.json#L15) script to convert the Xlsx to a json file that is optimized for the app to consume.

  The data is static in the app. There are no external APIs or data sources connected to this app. 

Copyright (c) Data Protection Mapping Project. All rights reserved.
Licensed under the MIT License.