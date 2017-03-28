This is using the current claw_vagrant as of 8296c2082070c84d079fc516594e7c57b7e368eb

I figured this out using this https://danemacmillan.com/how-to-configure-xdebug-in-phpstorm-through-vagrant/

## Information

You will need an exact copy of all your code inside and outside of Vagrant. You can probably share it all using synced folders if you'd like. But I setup just sharing the CLAW stuff I was going to be changing.

I have a MacBook Pro using Vagrant version 1.8.5 and Virtual Box 5.0.16 r105871.

I have Drupal 8.2.5 installed at `/sw/var/www/drupal-8` on my laptop.

The rest of my CLAW code is under `/sw/var/www/DAM2`, so:
```
/sw/var/www/DAM2/islandora
/sw/var/www/DAM2/islandora_collection
/sw/var/www/DAM2/claw-jsonld
...
```

**Note:** You can [use XDebug with REST requests](#using-xdebug-with-rest-requests)

## Steps 

1. Edit your Vagrantfile to add a synced_folder to include your live code. I added one new `synced_folder` below.

   So inside vagrant `/home/ubuntu/claw_code` maps to the directory under which all my CLAW code is.
   
```
# Setup the shared folder
  home_dir = "/home/ubuntu"
  config.vm.synced_folder ".", home_dir + "/islandora"
  config.vm.synced_folder "/sw/var/www/DAM2", home_dir + "/claw_code"
```

2. Bring up vagrant to build the machine, (if you haven't already).

3. Login to vagrant. When you run `vagrant ssh` watch the prompt when you get inside it will identify how vagrant sees your host machine's IP.

```
                      _______     
             \\ //   /   -^--\ |  
             ||||   / /\_____/ /  
  {\         ______{ }        /   
  {_}{\{\{\{|         \=@____/    
 <{_{-{-{-{-| ====---- >>>        
  { }{/{/{/{|______  _/=@_____    
  {/               { }        \   
             ||||  \ \______   \  
             // \\   \    _^_\ |  
                      \______/    




    __  _       ____  __    __ 
   /  ]| T     /    T|  T__T  T
  /  / | |    Y  o  ||  |  |  |
 /  /  | l___ |     ||  |  |  |
/   \_ |     T|  _  |l  `  '  !
\     ||     ||  |  | \      / 
 \____jl_____jl__j__j  \_/\_/  
                               
Last login: Wed Mar  1 20:48:43 2017 from 10.0.2.2
```

   So **10.0.2.2** is where PHPStorm will be.

4. Install xdebug (we don't currently, that could change)
   
   `sudo apt-get install php-xdebug`

5. To setup xdebug, edit the file `/etc/php/7.0/mods-available/xdebug.ini` it should look like this

```
zend_extension=xdebug.so
```
   
   I changed mine to

```
[xdebug]
zend_extension=xdebug.so
xdebug.idekey="debugit"
xdebug.remote_host=10.0.2.2
xdebug.remote_connect_back=1
xdebug.remote_enable=1
xdebug.remote_autostart=0
xdebug.remote_handler="dbgp"
```

   **Note**: the `remote_host` is the IP you got in step 3.

6. Restart apache, `sudo /etc/init.d/apache2 graceful`

7. Remap the islandora modules to the external ones, so you can edit in PHPStorm and see the results in vagrant

```
cd /var/www/html/drupal/web/modules/contrib
rm -rf islandora
rm -rf claw-jsonld
rm -rf islandora_collection/
ln -s /home/ubuntu/claw_code/islandora .
ln -s /home/ubuntu/claw_code/islandora_collection .
ln -s /home/ubuntu/claw_code/claw-jsonld .
```

   This because both sets of code should be up-to-date you shouldn't need to uninstall/re-install the modules.

8. Exit vagrant

9. Create a new PHPStorm "Project from existing files..."

10. Choose your Drupal files (`/sw/var/www/drupal-8` in my example). This will have you pick the Context Root, which is the top directory.

11. Once the Project is ready, go to _Project Preferences_ > _Directories_
    1. You'll see the directory you already added (`/sw/var/www/drupal-8`)
    1. **Add Context Root** and choice the source code directories (ie. `/sw/var/DAM2/islandora`)
    1. Repeat for all code your are replacing (I do islandora, islandora_collection and claw-jsonld)
    1. Click Apply to save.

12. Go to the _Project Preferences_ > _Languages & Frameworks_ > _PHP_ > 
    1. _Debug_ : Make sure Xdebug is on port 9000 (the default) and "Can accept external connections" is checked.
    1. _Servers_ : Add a new server for Vagrant, mine has:
        1. Host => localhost
        1. Port => 8000
        1. Debugger => Xdebug
        1. ✔️ Use path mappings 
        1. Project files: 
            1. `/sw/var/www/drupal-8` --> `/var/www/html/drupal/web`
            1. `/sw/var/www/DAM2/islandora` --> `/home/ubuntu/claw_code/islandora`
            1. `/sw/var/www/DAM2/islandora_collection` --> `/home/ubuntu/claw_code/islandora_collection`
            1. `/sw/var/www/DAM2/claw-jsonld` --> `/home/ubuntu/claw_code/claw-jsonld`
    1. _Drupal_ : ✔️ Enable Drupal integration, path is `/sw/var/www/drupal-8`, version is 8
    1. Click OK to save

13. Go to _Run_ > _Edit Configurations..._

   1. Expand the Defaults and find **PHP Web Application**.
       1. Make sure the _Server_ is the one you created before for Vagrant.
       1. Start URL is `/`
       1. Browser is whichever browser you use most, they each have a different way of enabling and disabling Xdebug. You choose.
   1. Click OK to save.

14. You should be ready to go. The test in the source article worked for me and I hope it works for you.

## Using XDebug with REST requests

To test how your code handles REST requests you can't simply use `curl` as it won't send the necessary cookie to get XDebug  to send your information. Luckily there is [Postman](https://www.getpostman.com/). You **must** use the native application (not the browser app).

Then you can follow [Postman's help](https://www.getpostman.com/docs/working_with_cookies) to set a cookie like

```
XDEBUG_SESSION=PHPSTORM; path=/; domain=localhost;
```

Then you can include this cookie in your POST/PATCH/GET/PUT/DELETE/etc request and activate your breakpoints via XDebug.