# Steps to follow
1. Clone git repo to your local machine
2. Create your branch and checkout your branch
3. Create a homestead box and edit the homestead.yml by `homestead edit` on your local machine
4. Make changes in the homestead.yml accordingly
![](http://i.imgur.com/9ihJ7RO.png)
5. Edit .env file in CS4320TeamX/ as following
![](http://i.imgur.com/1m3bNqB.png)
6. edit your /etc/hosts file `sudo vim /etc/hosts` on your local machine
![](http://i.imgur.com/RUNoGJR.png)
7. launch the virtual machine by `homestead up`
8. log into the vm by `homestead ssh`
8. Navigate to the repo on the VM 
10. install all the required packages by `composer install` on the homestead VM
11. Migrate all the databases by `php artisan migrate` on the homestead VM
12. Seed the User database with dummy data using `php artisan db:seed`
13. Open the app URL on browser and you're are done!!