Packaging process consists of several steps
1. Update version information in packaging files and checking whether packages are being built successfully: At this step, packaging configuration files   packaging type specific files (i.e. deb and rpm) are updated with the new version information

Files and the changes performed in the files are as below

* Packaging configuration files
    * test

2. Build and publish packages into packagecloud repo
3. Build and publish packages into Microsoft Packages
4. Update version information for docker images 
5. Build and publish docker images
6. Update version information for pgxn
7. Create an issue for pgdg repositories

Some steps is not executed for some applications. 
Steps to be applied accord,ng to the applications

|Application                  |Applied steps|
|-----------------------------|-------------|
|   citus                     | 1,2,4,5,6,7 |
|citus-enterprise             | 1,2,3       |
|pg-auto-failover             | 1,2         |
|pg-auto-failover-enterprise  | 1,2,3       |
