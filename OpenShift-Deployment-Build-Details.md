<h1>Repository Deployment</h1>

<p>OpenShift: https://www.openshift.com/</p>
<p>We will now be deploying our GitHub Repository using OpnShift</p>

<p>To Access Details of our OpenShift Account, Visit: 
<p>https://openshift.redhat.com/app/login?then=%2Fapp%2Fconsole</p>

<p>Username: cs4320teamx@yahoo.com</p>
<p>Pass: PokemonRocks!</p>

![openshift1](http://i.imgur.com/eovGljG.jpg)

Note our domain name is: accesszou

We are using a Laravel 5 Application setup on OpenShift.
Note, PHP 5.4 is installed, as well as PostgreSQL 9.2
 
![openShift2](http://i.imgur.com/Xre8HTB.jpg)

The SSH to our Account is: ssh://5639573e2d5271b8a0000188@php-accesszou.rhcloud.com/~/git/php.git/

![openShift3](http://imgur.com/bFW56gi.jpg)
 
<h2>Accessing</h2>
(Note, you may need an authentication token to access if you wish to directly SSH into the platform). 

If you want to SSH into it via putty, refer to: https://developers.openshift.com/en/managing-remote-connection.html#download-the-putty-installer

On how FTP'ing into it as well (simplifies viewing/file manipulation if needed) : https://blog.openshift.com/using-filezilla-and-sftp-on-windows-with-openshift/



<h2>Building/Deploying</h2>
To update the site, you must sign into jenkins here: https://jenkins-accesszou.rhcloud.com/login?from=%2F

Username: admin
Pass: PokemoneRocks!

![jenkins2](http://imgur.com/BkGn41p.jpg)

Once logged in, click php-build
 
![jenkins3](http://i.imgur.com/oS08dOD.jpg)

Finally, click Build Now and the project should build~

 ![jenkins4](http://imgur.com/jnMhqt4.jpg)
