Present:
Eli
Manolo
Ippei
Matthew
Vineet
Hanming

## Presentation by Manolo
Manolo has created an entry point script for python to get the system information out of a system. Validation was done in bin/bash so its usable for whatever is on the machine. Runs docker inspect to get the documentation. The script gives information about base images, as well as actual images. Lists software specs, distro, python version, list of python packages from requirements.txt and what's installed. Keep the validation as language agnostic as we can, if we start validating multiple languages. 