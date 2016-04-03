## Install the service in your Service Now instance

Download the latest release from this repository. There are two files:
* The update set
* A XML-File of the scheduled job

1. Login as an admin
2. Go in "Retrieved Update Sets" and run "Import Update Set from XML"
3. Preview and commit the update set
4. In Navigator the application "Dashboard App Service" is now available
5. Go to Roles and search the role "dbss"
6. Assign this role to groups or user which should use the app
7. Go to Roles and search the role "dbss_admin"
8. Assign this role to groups or user which should maintain the settings of the dashboard app
9. Got to "System Definition" / "Scheduled Jobs" and import the XML-File with the scheduled job definition (sysauto_script_SDBS_refresh.xml)
10. Set time period for running of the job. Recommendation: 1 hour
11. Execute the jobs ones with "Execute Now".