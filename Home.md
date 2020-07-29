# CNES LEQUAL sonar-scanner image

Wiki of the pre-configured sonar-scanner image of CNES LEQUAL.

## List of scripted integration tests

The `tests/` folder contains both the tests scripts and some dummy projects to analyze.

1. shell1
  * file: shell1.bash
  * purpose: Check that ShellCheck can be launched from within the container to analyze scripts in the project.
1. shell2
  * file: shell2.bash
  * purpose: Check that the sonar-scanner can analyze a shell project and sends its results to the server.
