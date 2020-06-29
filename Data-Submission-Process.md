### From Scratch
 1. Clone the data-preview branch to a new directory
    * _git clone --branch data-preview https://github.com/microsoft/data-protection-mapping-project_
 1. Move into the new directory
    * _cd data-protection-mapping-project_
 1. Modify the [Xlsx file](https://github.com/microsoft/data-protection-mapping-project/blob/master/src/assets/database.xlsx).
 1. Commit changes back to data-preview branch:
    * _git add ._
    * _git commit -m "Descriptive commit message."_
    * _git push_
 1. Create a [pull-request](https://github.com/microsoft/data-protection-mapping-project/compare/master...data-preview).
 1. Test that the data is as expected on the [preview url](https://dataprotectionmappingpre.z5.web.core.windows.net/).
 1. Review, complete, and merge pull request.
 1. Test that the data is as expected on the [production url](https://dataprotectionmapping.z21.web.core.windows.net/).

For reference here is the [dev url](https://dataprotectionmappingdev.z21.web.core.windows.net/).

Alternatively you can use a Git GUI for this process.

Copyright (c) Data Protection Mapping Project. All rights reserved.
Licensed under the MIT License.