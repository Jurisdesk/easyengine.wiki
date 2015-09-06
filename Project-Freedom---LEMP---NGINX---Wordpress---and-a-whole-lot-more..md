## Welcome to freedoms - what does that mean?  Well it essentially means that I am going to rewrite this entire script and implement the things that drive me nuts.  The end goal is to have only a provisioned server and cut out the "fat" and allow for freedom to develop the way you want. 

Why reinvent the wheel if the wheel is already invented.  Improve the wheel.   Make it do what you want.  Integrate it how you want with what you want how you want and when you want.  

TODOS:

1.  Implement duplicator shell script to proxy pass static content to aws/rackspace/gcloud/digital ocean and have each one serving static content based on the geolocation of the end user.   

2.  Implement a backup system for that takes place server side. No plugins limiting you to have to use their plugin.  Gunzips the data but allows for extraction and download from your cloud provider or cloud storage provider.  This is because I am tired of relying on others and their work that is designed to bring $$$$$$$ in.   This project is designed to help.   This feature is going to be amazing and here is why - high availability made easy.  To elaborate as the last thing I want is for anyone to be confused, as I know that beginners and advanced users will be looking at this.  I'm sorry to all the advanced devs out there - but I'm cutting into your profit margin here and "de-regulating" duplication and backups for wordpress.  The goal is to speed up the development time of the tedious tasks without forcing you to ever have to use this script again.  

3.  Move adminer, admin tools, phpmyadmin off a port and put it where it belongs - remotely accessible for those of us that implement HSTS, OCSP stapling, verification - and overall look to create secure ssl site that passes every cert test with flying colors.

4.  Furthermore if you want to implement ssl on certain pages only, and keep your blog on port 80 saving the "extra load" caused by the ssl handshake.  3 areas should be secure - login, checkout system, and admin.  Anything else, protect it with a password - eg. protected content.  

5.  Once this is done... We will see.  This is public, let's do this and anyone is welcome to join this project.  We are going to call it project freedom.    