[Understanding Fingerprints and Vulnerability Checks](https://github.com/BrianWGray/cmty-nexpose-checks/wiki/Understanding-Fingerprints-and-Vulnerability-Checks)

Index of cmty vulnerability checks

## xpath_webapps.xml
    xpath_webapps.xml

Summary: 
Provides signatures used by some of the vulnerability checks below.

Common location:
/opt/rapid7/nexpose/plugins/webapp-fp/custom/xpath_webapps.xml

Status:
Per signature description within xpath_webapps.xml
## cmty-http-ricoh-no-password
    cmty-http-ricoh-no-password.xml
    cmty-http-ricoh-no-password.vck
   
Summary: 
Checks for Un-authenticated access to Ricoh Docment servers.

Common location:
/opt/rapid7/nexpose/plugins/java/1/CustomScanner/1/

Status: Active	
	
Requires: 

## cmty-http-synology-CVE-2013-6955
    cmty-http-synology-CVE-2013-6955.xml
    cmty-http-synology-CVE-2013-6955.vck
    cmty-http-synology-CVE-2013-6955_4_0.vck
    cmty-http-synology-CVE-2013-6955_4_1.vck
    cmty-http-synology-CVE-2013-6955_4_2.vck
    cmty-http-synology-CVE-2013-6955_4_3.vck
    

Summary: Checks Synology disk units for CVE-2013-6955.

Common location:
/opt/rapid7/nexpose/plugins/java/1/CustomScanner/1/

Status: Developement

Requires: 
DiskStation signature within xpath_webapps.xml