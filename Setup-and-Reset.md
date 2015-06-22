To initialise the application the user is only required to navigate to the URL where the application has being deployed and a setup page will be shown, e.g. <http://localhost:8080/generator>. 

The application requires a system file at `/etc/generator/` (configured in the web.xml file), with write privileges for creating a init file that will be used as a flag for setting the system up.

The Setup process will create a system user in Virtuoso and the administrator user provided in the configuration file. It will also create and add required information on the system graphs. 

To reset the application for taking into account a new configuration, you need to delete the  file created in `/etc/generator/init.txt`, and navigate to the workbench url where the setup page will be shown. Make sure to select the reset checkbox in order to delete previous data.