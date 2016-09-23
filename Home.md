### Installation Guide for Shibboleth on i2b2 server against single IdP ###

**For best results with the i2b2-1.7 source code, use the VM image for i2b2 version 1.7.04, which runs CentOS.**<br>
https://www.i2b2.org/software/download.html?d=365

**If you prefer to build a test server on VirtualBox, convert the VMWare VM image using these instructions.**<br>
http://www.howtogeek.com/125640/how-to-convert-virtual-machines-between-virtualbox-and-vmware/

**Check the Operating System compatability.  This is necessary for the Shibboleth install on CentOS.**<br>
`#uname -a`

**Installing Shibboleth service provider on Linux:**
https://wiki.shibboleth.net/confluence/display/SHIB2/NativeSPLinuxRPMInstall

**Reference this if using the CentOS 6.5 image above:**<br>
https://wiki.shibboleth.net/confluence/display/SHIB2/NativeSPLinuxRH6

**Integration with Apache:**<br>
https://wiki.shibboleth.net/confluence/display/SHIB2/NativeSPApacheConfig

_Download the XML Metadata.txt file:_<br>
https://i2b2-uw.uwhealth.org/Shibboleth.sso/Metadata

_Update configuration in /etc/httpd/conf/httpd.conf_<br>
`#ServerName i2b2-uw.uwhealth.org:80`<br>
`#UseCanonicalName On`<br>
`#UseCanonicalPhysicalPort <--- ignore, despite what documentation says`<br>

_Upload XML Metadata.txt file:_<br>
http://www.testshib.org/register.html

_Configure Shibboleth XML:_<br>
http://www.testshib.org/configure.html<br>
* Change Hostname based on i2b2-uw.uwhealth.org name
* Click “Create Me”
* Save as shibboleth2.xml
* move to /etc/shibboleth/shibboleth2.xml

**NOTE: Services must be started in proper sequence because of dependencies**

_Check the status of the Services when using Shibboleth:_<br>
`#service httpd status`<br>
`#service tomcat status`<br>
`#service jboss status`<br>
`#service shibd status`<br>

_Stop Services when using Shibboleth:_<br>
`#service httpd stop`<br>
`#service tomcat stop`<br>
`#service jboss stop`<br>
`#service shibd stop`<br>

_Start Services when using Shibboleth:_<br>
`#service shibd start`<br>
`#service jboss start`<br>
`#service tomcat start`<br>
`#service httpd start`<br>




