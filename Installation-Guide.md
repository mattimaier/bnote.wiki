To install the software you need to fullfil the following requirements:
* Apache HTTPd 2 Webserver with at least 100mb disc space
* PHP 5.1.2 (for version <2.3), PHP >=5.3 (since version 2.4) or higher installed on the webserver
* .htaccess usage activated, i.e. mod_rewrite on
* File access to the webserver, e.g. using FTP
* HTTP(s) access to the webserver
* MySQL 5.1 or higher Database Server

## Get BNote Running
This is how you get BNote to run on your webserver:

1. Download the latest release zip
2. Extract the zip
3. Upload the files to your server.
4. Open your browser and navigate to the address where you uploaded the files.
5. In case you were successful installing the software, you should see the installation wizzard. Just go through.
6. After finishing the installation wizzard, make sure to delete the `install.php` file.
7. Login to BNote as the admin user and go to "Konfiguration". Add the Google Maps and the ATrigger.com Keys if you want to use these features.

### Google Maps API Key
This key is needed to display locations on a map, e.g. in the locations and start module.

1. Go to https://console.developers.google.com and login with your Google Account (or create one if you don't have one)
2. Create a new project to receive a fresh API Key
3. Enable the "Google Static Maps API" and the "Google Maps JavaScript API"
4. Copy your API Key into the configuration of BNote.

### ATrigger.com Keys and Setup
This service is needed so BNote can send notifications to users to remind them about telling if they participate in a rehearsal/concert and if they have voted so far.

1. Go to http://atrigger.com/
2. Create an account
3. Insert the API Key and Secret in the Configuration
4. Upload the ATriggerDevice.txt file to the root of your server. So if you run BNote here: http://my.server.com/BNote you have to upload this file to my.server.com's root directory.

## Development Setup
For local installations of the software on your computer (e.g. for development purposes) please install the components mentioned above separately or use XAMPP or similar software.

Once you have set up your server system, clone the repository. Then you need to remove the BNote/config files and you can remove whatever unnecessary data is in BNote/data/*.

## Patch, Hotfix, Update, Addons Installation
In the releases folder of this repository you can find a set of updates, addons, patches, hotfixes and more. To install them, download the zip file and read the instructions in the readme.txt file. There it's described how to install the update/patch/fix/addon.
