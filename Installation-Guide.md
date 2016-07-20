To install the software you need to fullfil the following requirements:
* Apache HTTPd 2 Webserver with at least 100mb disc space
* PHP 5.1.2 (for version <2.3), PHP >=5.3 (since version 2.4) or higher installed on the webserver
* .htaccess usage activated, i.e. mod_rewrite on
* File access to the webserver, e.g. using FTP
* HTTP(s) access to the webserver
* MySQL 5.1 or higher Database Server

## Ensemble Installation

1. Upload the files to your server. Make sure the .htaccess files have been uploaded and they are working.
2. Open your browser and navigate to the address where you setup the software. In case you were successful installing the software, you should see the installation wizzard.
3. After finishing the installation wizzard, make sure to delete the `install.php` file.

## Development Setup
For local installations of the software on your computer (e.g. for development purposes) please install the components mentioned above separately or use XAMPP or similar software.

Once you have set up your server system, clone the repository. Then you need to remove the BNote/config files and you can remove whatever unnecessary data is in BNote/data/*.

## Patch, Hotfix, Update, Addons Installation
In the releases folder of this repository you can find a set of updates, addons, patches, hotfixes and more. To install them, download the zip file and read the instructions in the readme.txt file. There it's described how to install the update/patch/fix/addon.
