Present:
Eli
Manolo
Ippei
Matthew
Vineet
Hanming
Eric

## Presentation by Manolo
Manolo has created an entry point script for python to get the system information out of a system. Validation was done in bin/bash so its usable for whatever is on the machine. Runs docker inspect to get the documentation. The script gives information about base images, as well as actual images. Lists software specs, distro, python version, list of python packages from requirements.txt and what's installed. Keep the validation as language agnostic as we can, if we start validating multiple languages. This script builds in layers base -> build -> validation, this makes the construction easier if you need to build on a container. You can have a couple of base images then build off of those validation. 