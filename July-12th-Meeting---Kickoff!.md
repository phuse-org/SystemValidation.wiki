_Slide deck on teams_

## Introductions

- Eli Miller
Developer at Atorus. Developed several R Packages and active in RValidationHub and others. Manages Atorus containers

- Eric Milliman
Data Scientist at Biogen. Experience with R and Python. Just helped with a R system validation project. General scientific computing expertise

- Vineet Sharma
Statistical programmer at Sarepta. Experience with SAS, some R. Has performed a SAS server validation in the past

- Kelci Miclaus
Statistical director at Veeva, came from SAS institute. Has worked on the interaction between R and SAS in environments

- Manolo Corte
DevOps Engineer at Nipoh. Builds containers and has experience with Python.

- Adrian Olszewski
Statistics at 2KMM, working on eCTD created from R. Has performed validation of R and found problems that RValidationHub hasn't addressed

## Phase One Deliverable
Idea behind phase one is to create a script that does the tests native to the statistical environment and displays information about the system and any issues.

KM - Would we include tests from NIST? There is a lot of guidance there for statistical systems and security. Tests for comparing numerical distribution might be useful in this case.
AO - We've had issues with NIST in the past. It's very basic and doesn't cover more complex things we must verify. A similar issue with using textbook examples because they aren't complex and usually don't do numerical optimization. A repository of tests is crucial for the use of R. Also an authority for 'correctness' would help.

## Phase Two Deliverable
This part would be the creation of a process for tests that can be contributed from industry. This would build on the process that we have currently.

EM - What are we validating? The system itself or R?
EM - Generally the focus is on the part of the environment that the user would be interacting with. When you have to start validating the system down to the bare metal that become problematic.
MC - By doing this in virtualized environments the process will also validate the container along with the environment

## Phase Three Deliverable
This would focus on the system itself being generalizable so we can send this off to a reviewer with dynamic graphics. There were issues with submitting a container to the FDA so this builds off of those lessons learned.

## Schedule and Next Steps
We will meet bi-weekly at the same time. Workflow will use GitHub Projects

