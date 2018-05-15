## Configuring Source Code Location


### Opening Attack Surface Detector Tab
Select the *Attack Surface Detector* tab
<br>
[[resources/asdTab.png]]

### Opening Options Page
In the header of the *Attack Surface Detector* tab, select the *options* tab, and an options page will be shown.
[[resources/optionsDialogV2.png]]

Target URL configuration is separated unto four distinct parts; Host, Port, Path(optional), and Use HTTPS. These are then combined to form the URL to which the endpoints will be attached, in order to form requests. 
http://localhost:8080/spring-mvc-showcase would be configured as follows:

[[resources/targetConfigured.png]]


The user is now ready to import endpoints.


### Optional: Endpoints without Server
If the user does not have the web application running on a server, but still wishes to generate endpoints, they simply need to leave host/port blank. When the user selects *Import Endpoints from Source,* a dialog asking for target configuration will appear. Clicking *skip* while withholding target URL information will generate the endpoints without making any server requests.

