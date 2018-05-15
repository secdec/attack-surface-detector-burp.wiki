## Attack Surface Detector Plugin Installation
### Install Burp
1. Download and install the latest build of PortSwigger BurpSuite from http://portswigger.net/burp/ 
### Professional
* Scanner functionality available.
* The plugin will run source code analysis and seed endpoints into the target sitemap, and optionally run the spider and active scanning functionality.
### Free
* Scanner unavailable
* Plugin will run source code analysis and send seeded endpoints to *Target* and *Spider*; Scanner will not run
2.	Launch application

### Building Attack Surface Detector
1.  Install Maven. - https://maven.apache.org/install.html
2. Clone Attack Surface Detector repository - https://github.com/secdec/attack-surface-detector-burp 
3. Navigate to the Source Code Directory, open terminal, and run the command `mvn clean package`
4. The plugin will be located in the target folder named attacksurfacedetector-release-#.jar

### Install Attack Surface Detector Plugin
1. Go to *Extender* tab 
2. Click Add in *Burp Extensions* section
2. In the popup, browse to attacksurfacedetector-release-#.jar
3. Click Open (Note: The plugin file must be named attacksuracedetector-release-#.jar, where "#" is some number. This should be the default name when you download/grab the plugin.)
4. Notice a new tab should now be available *Attack Surface Detector*


