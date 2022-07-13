Download: https://windows.php.net/downloads/pecl/releases/ssh2/1.3.1

* Important to check your PHP information to be able to install the correct library and avoid errors

* create a file with the extension .php in the root of your xampp server.

``` 
<?php
echo phpinfo();
``` 

![image](https://user-images.githubusercontent.com/6774062/178118138-8e06ce4b-d987-4bcc-8a1f-000c50ee6d26.png)

* based on this information download the version for php 8.1 *ts-vs16-x64*

![image](https://user-images.githubusercontent.com/6774062/178118192-3b5ca2bb-e35f-4d9d-ba34-a417bf55b839.png)


* Copy files to *c:\xampp\php\ext* folder
* Edit php.ini: extension=php_ssh2.dll
* Restart xampp

* In Xampp Shell check if the extension has been installed: php -m:

![image](https://user-images.githubusercontent.com/6774062/178117438-18eb1953-2cf9-4c60-a70b-703f4c57e41d.png)
