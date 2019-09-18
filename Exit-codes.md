Region Fixer returns exit codes as linux CLI usually do. Since version 0.2.3 the exit codes are:
*  0 - Everything ok, the scan finished successfully and no problems were found
*  1 - Region fixer crashed
*  2 - Nothing to scan
*  20 - The command used to run Regionfixer is incorrect and couldn't run
*  3 - The scan completed succesfully but problems have been found in the world
