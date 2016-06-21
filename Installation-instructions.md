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
6. Check the Dashboard App service Application for containing configuration data in level 1 - 3
If no configuration data imported, import the XML-File "sdbs_DemoData.xml". 
(Go in List of Level 1 and use "Import XML")
7. Go to Roles and search the role "dbss"
8. Assign this role to groups or user which should use the app
9. Go to Roles and search the role "dbss_admin"
10. Assign this role to groups or user which should maintain the settings of the dashboard app
11. Go to "System Definition" / "Scheduled Jobs" and import the XML-File with the scheduled job definition (sysauto_script_SDBS_refresh.xml)
12. Set time period for running of the job. Recommendation: 1 hour
13. Execute the jobs ones by "Execute Now".