Welcome to the BattlePHP wiki!

## Requirements 
- PHP 5.4 / MySQL
- Smarty or Brainy (currently included in the src/battle/lib folder, soon to be installed via composer)

## Installation
- Download and unzip in your web directory
- Go to http://[your_web_directory]/src/battle/ in your favorite browser

Optional (for examples/apps that require a MySQL database connection) :
- Change your database access in config/config.php
- Execute the "install.sql" of every app you wish to install (in : app/[app_name]/_install/) 

## Dev Tips
### Using Less / Winless
- Download [Winless](http://winless.org/), install it and run it
- Click "Add folder" and select your less folder (for example /app/sawhat/public/less)
- Select files to compile ("_[name].less" files shouldn't be selected)
- Click the "Minify" checkbox
- Go to File > Settings and check "Automatically compile files when saved"
- Other options are up to you
