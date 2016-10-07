# EPICO REST API Setup Guide
## Creating a configuration profile

EPICO REST API is modular, as it is organized in domains. Each domain is defined by a configuration profile, which must have a section like this:

```ini
[epico-api]
name=BLUEPRINT Release 2016-08
release=2016-08
backend=EPICO
```

where `backend` parameter is the EPICO backend used to answer the queries. For `EPICO` backend, the configuration profile must also be based on the ones written for (EPICO data loading scripts)[https://github.com/inab/EPICO-data-loading-scripts/wiki/Data-Loading-Guide], as it has to contain a pointer to the used data model, as well as the connection parameters to the Elasticsearch database instance which contains the data.

If you are using the `epico-rest` user, and its home directory is in `/home/epico-rest`, all the configuration profiles must be placed in `/home/epico-rest/EPICO-REST-API/config`. These files must have a `.ini` extension, and those ones of the same backend must have a unique value for `release` parameter.

## Apache Web Server setup with a virtual host (in CentOS and Ubuntu)

1. As root, you have to install and setup Apache:
	
	```bash
	# This is for CentOS
	yum install -y httpd
	```
	
	```bash
	# This is for Ubuntu
	apt-get install apache2
	```

2. If you are going to use `epico-rest.cgi`, you optionally have to install [http://mpm-itk.sesse.net/](MPM ITK) and enable it *without switching off* MPM prefork, in order to run it as the user you have created:
	
	```bash
	# This is for CentOS
	yum install -y httpd-itk
	sed -i 's/^#\(LoadModule \)/\1/' /etc/httpd/conf.modules.d/00-mpm-itk.conf
	```
	
	```bash
	# This is for Ubuntu
	apt-get install libapache2-mpm-itk
	a2enmod mpm_itk
	```
	
	Next, you have to enable `cgi` module:
	
	```bash
	# This is for Ubuntu
	a2enmod cgi
	```
	
	You have to put next Apache configuration block inside de virtualhost definition, in order to enable the API handler at /epico-api:
	
	```apacheconf
	<IfModule mpm_itk_module>
		AssignUserId epico-rest epico-rest
	</IfModule>
	
	# This line is needed if you locally installed the Perl modules needed
	SetEnv PERL5LIB /home/epico-rest/perl5/lib/perl5
	
	ScriptAlias "/epico-api" "/home/epico-rest/EPICO-REST-API/epico-rest.cgi"
	<Directory /home/epico-rest/EPICO-REST-API>
		AllowOverride None
		SetHandler cgi-script
		Options ExecCGI SymLinksIfOwnerMatch
		
		# These sentences are for Apache 2.2 and Apache 2.4 with mod_access_compat enabled
		<IfModule !mod_authz_core.c>
			Order allow,deny
			Allow from all
		</IfModule>
		
		# This sentence is for Apache 2.4 without mod_access_compat
		<IfModule mod_authz_core.c>
			Require all granted
		</IfModule>
	</Directory>
	```
	
3. If you are going to use `epico-rest.fcgi` you have to install [https://httpd.apache.org/mod_fcgid/mod/mod_fcgid.html](mod_fcgid):

	
	```bash
	# This is for CentOS
	yum install -y mod_fcgid
	```
	
	```bash
	# This is for Ubuntu
	apt-get install libapache2-mod-fcgid
	a2enmod fcgid
	```
	
	You optionally have to install [https://httpd.apache.org/docs/2.4/mod/mod_suexec.html](mod_suexec), if you want the FCGI run as `epico-rest`
	
	```bash
	# This is for Ubuntu
	apt-get install apache2-suexec
	a2enmod suexec
	```

	You have to put next Apache configuration block inside de virtualhost definition, in order to enable the API handler at /epico-api:
	
	```apacheconf
	<IfModule mod_suexec>
		SuexecUserGroup epico-rest epico-rest
	</IfModule>
	
	
	FcgidIOTimeout 300
	FcgidMaxRequestLen 104857600
	# This line is needed if you locally installed the Perl modules needed
	FcgidInitialEnv PERL5LIB /home/epico-rest/perl5/lib/perl5
	
	ScriptAlias "/epico-api" "/home/epico-rest/EPICO-REST-API/epico-rest.fcgi"
	<Directory /home/epico-rest/EPICO-REST-API>
		AllowOverride None
		SetHandler fcgid-script
		Options ExecCGI SymLinksIfOwnerMatch
		
		# These sentences are for Apache 2.2 and Apache 2.4 with mod_access_compat enabled
		<IfModule !mod_authz_core.c>
			Order allow,deny
			Allow from all
		</IfModule>
		
		# This sentence is for Apache 2.4 without mod_access_compat
		<IfModule mod_authz_core.c>
			Require all granted
		</IfModule>
	</Directory>
	```
4. You can check whether the service is working trying to access `http://127.0.0.1/epico-api` using either a browser or through command line. The JSON answer should be something similar to the next:

	```json
	[
		{
			"domain_id": "EPICO:2016-08",
			"release": "2016-08",
			"is_instantiated": false,
			"domain_name": "BLUEPRINT Release 2016-08"
		}
	]
	```
	And if you access `http://127.0.0.1/epico-api/EPICO:2016-08`, the answer should be similar to next, in instantiated state:
	```json
	{
		"domain_id": "EPICO:2016-08",
		"release": "2016-08",
		"is_instantiated": true,
		"domain_name": "BLUEPRINT Release 2016-08"
	}
	```
