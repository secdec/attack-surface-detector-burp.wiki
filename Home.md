[[resources/ASD-logo.png]]

## Introduction

During web application penetration testing, it is important to enumerate your application's attack surface. While Dynamic Application Security Testing (DAST) tools (such as Burp Suite and OWASP ZAP) are good at spidering to identify application attack surfaces, they will often fail to identify unlinked endpoints and optional parameters. These endpoints and parameters that aren't found often go untested, which can leave your application open to an attacker.

## What is the Attack Surface Detector? 


This tool is the Attack Surface Detector, a plugin for Burp. This tool figures out the endpoints of a web application, the parameters these endpoints accept, and the data type of those parameters. This includes the unlinked endpoints a spider won't find in client-side code, or optional parameters totally unused in client-side code. The plugin then imports this data into Burp so you view the results, or work with the detected endpoints and parameters from the target site map.


[[resources/burpHome.png]]

## How it Works
The Attack Surface Detector uses static code analyses to identify web app endpoints by parsing routes and identifying parameters (with supported languages and frameworks).

### Quick Start

1. [Install Attack Surface Detector plugin in Burp](https://github.com/secdec/attack-surface-detector-burp/wiki/Installation)
2. [Configure source code location in the options dialog](https://github.com/secdec/attack-surface-detector-burp/wiki/Source-Code-Configuration)
3. [Configure target URL in the options dialog](https://github.com/secdec/attack-surface-detector-burp/wiki/Target-URL-Configuration)
4. [Import endpoints](https://github.com/secdec/attack-surface-detector-burp/wiki/Import-endpoints)


