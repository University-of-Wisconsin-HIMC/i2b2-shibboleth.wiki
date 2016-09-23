### Installation Guide for Shibboleth on i2b2 server against single IdP ###

**For best results with the i2b2-1.7 source code, use the VM image for i2b2 version 1.7.04, which runs CentOS.**<br>
https://www.i2b2.org/software/download.html?d=365

**Check the Operating System compatability.  This is necessary for the Shibboleth install on CentOS.**<br>
`#uname -a`

**Installing Shibboleth service provider on Linux.**
https://wiki.shibboleth.net/confluence/display/SHIB2/NativeSPLinuxRPMInstall

Download the XML Metadata.txt file
https://{web-server}/Shibboleth.sso/Metadata
https://i2b2-uw.uwhealth.org/Shibboleth.sso/Metadata

**Integration with Apache.**
https://wiki.shibboleth.net/confluence/display/SHIB2/NativeSPApacheConfig

_Update configuration in /etc/httpd/conf/httpd.conf_

`#ServerName i2b2-uw.uwhealth.org:80`
`#UseCanonicalName On`
`#UseCanonicalPhysicalPort <--- ignore`

_Upload XML Metadata.txt file_
http://www.testshib.org/register.html

_Configure Shibboleth XML_
http://www.testshib.org/configure.html
> Change Hostname based on {web-server} name > Click “Create Me” > Save as “shibboleth2.xml > move to /etc/shibboleth/shibboleth2.xml

**NOTE: Services must be started in proper sequence**

_Stop Services when using Shibboleth:_

`#service httpd stop`<br>
`#service tomcat stop`<br>
`#service jboss stop`<br>
`#service shibd stop`<br>

_Start Services when using Shibboleth:_

`#service shibd start`<br>
`#service jboss start`<br>
`#service tomcat start`<br>
`#service httpd start`<br>




