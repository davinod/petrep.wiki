1. Install myphpadmin (It may be easily found in internet) ;

2. Check you can access myphpadmin through http://localhost/myphpadmin ;

3. Open the file config.inc.php under myphpadmin installation folder and add the following DB:

   `/* Authentication type */`
   `$cfg['Servers'][$i]['verbose'] = 'RDS AWS pet_dev_db';`
   `//$cfg['Servers'][$i]['auth_type'] = 'cookie';`
   `$cfg['Servers'][$i]['auth_type'] = 'config';`
   `$cfg['Servers'][$i]['user'] = '$RDSuser';`
   `$cfg['Servers'][$i]['password'] = '$RDSpwd';`
   `/* Server parameters */`
   `$cfg['Servers'][$i]['host'] = '$AWShostname';`
   `$cfg['Servers'][$i]['port'] = '$AWSportnumber';`
   `$cfg['Servers'][$i]['connect_type'] = 'tcp';`
   `$cfg['Servers'][$i]['compress'] = false;`
   `/* Select mysql if your server does not have mysqli */`
   `$cfg['Servers'][$i]['extension'] = 'mysqli';`
   `$cfg['Servers'][$i]['AllowNoPassword'] = true;`

4. If in Linux, run:

   `$ sudo service apache2 restart`

5. Try to access via myphpadmin, now a new database will pop up in the database selection field ;

6. If this is still not working, [check how to configure a VPN and security groups](https://github.com/davinod/petrep/wiki/AWS---How-to-create-a-VPN-and-security-groups-to-access-RDS) ;