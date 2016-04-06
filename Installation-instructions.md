## Install the service in your Service Now instance

This application requires the plugin "Custom Charts".

Download the latest release from this repository. There are two files:
* The update set (sys_remote_update_set_....xml)
* A XML-File of the scheduled job (sysauto_script_SDBS_refresh.xml)

1. Login as an admin
2. Go in plugins and activate the plugin "Custom Charts"
3. Go in "Retrieved Update Sets" and run "Import Update Set from XML" with the file "sys_remote_update_set_....xml".
4. Preview and commit the update set
5. In Navigator the application "Dashboard App Service" is now available
6. Go to Roles and search the role "dbss"
7. Assign this role to groups or user which should use the app
8. Go to Roles and search the role "dbss_admin"
9. Assign this role to groups or user which should maintain the settings of the dashboard app
10. Got to "System Definition" / "Scheduled Jobs" and import the XML-File with the scheduled job definition (sysauto_script_SDBS_refresh.xml)
11. Set time period for running of the job. Recommendation: 1 hour
12. Execute the jobs ones with "Execute Now".