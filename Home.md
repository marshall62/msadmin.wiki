Welcome to the msadmin wiki!

## Build/Deploy MSAdmin

Note:  The settings.py file is not included in the repository because it contains database credentials.   
A version of the file appropriate for development machines is available from me.   Email me to request a copy.
Or if you have access to rose, you can grab it from there and make the necessary modifications to it so that it will work with your machine and database.

The file is in /mnt/net/django/msadmin/msadminsite/settings.py and has values appropriate for that machine.  Be careful not to mess it up.   It is configured to create error logs and to send emails to admins if errors happen.

To deploy and build a new release on rose:

    cd /mnt/net/django/msadmin
    sudo git pull
    sudo ./deploy.sh    (this will copy static files like javascript into place within apache)
    sudo /etc/init.d/httpd restart   (restarting apache will pickup the new sources you pulled into this location)

Apache uses modwsgi to run django and is configured in the /etc/httpd/conf.d/wsgi.conf to point at the virtualenv that contains the necessary stuff for running the msadmin application.

## Users:

MSAdmin was designed to be used by administrators only.   NOT TEACHERS!  There is a separate teacher tool for teachers to get reports and set up their classes.   

Some provision has been made to allow users who are not knowledgeable about Mathspring to create math problems using only that section of the software.   I created some tools rather quickly that allows us to create these types of users.   The users section of MSAdmin will allow you to create users that can access the math problem part of the tool.   There is also an area for creating admin users for mathspring's admin tool.

I only began the work of building out the site so that it checks for logged in users with the correct level of access.  If you look at the processing of requests within the qa (quickAuth) section of msadmin you will see that the functions are annotated to check for a logged in user.  It's a nice clean way to protect these functions from being run by a non logged in user and will take care of requesting credentials and returning the user to the page they wanted.   This is built on top of the django authentication system which has its own db tables to manage users and super users.   Note:  there are only two super users, mohit and me.  

The rest of the msadmin site should be similarly protected with annotations so that only logged in users can run the various functions to modify aspects of the system.

## MS Admin Editors
1. Quick Auth.   For editing and creating the math problems that form the content of Mathspring. 
  
1. Strategy Author (sa2 package,  old dead code lives in the sa package).   This is where tutoring strategies are manipulated.  Also within this section are some controls for setting the class configuration (select "configure a class with tutoring strategies" and select a teacher and class).   If your class has a post test you will be able to turn on the post test here.  Also if you wish to use mouse-tracking for Grit experiments you can turn it on here.

1. Surveys.  Pretest/Posttest PreSurvey/PostSurvey creation.   Once you have created a pre/post survey you put it into a class by making sure the class uses a strategy that includes Pretest or Posttest within its login strategy component.  You need to make sure that the Pretest or Posttest intervention is correctly configured to use the given pretest or postest which is taken from a pulldown menu that contains the names of the various active surveys in the system.

1. Topics.  This is a partially built out area to make it easier to work with topics.  Currently it lists all the topics in the system.  If you select a topic, it will show all the problems in that topic.  There are search boxes that allow you to filter the search.  You can delete problems from a topic.   This will disconnect the problem from a topic but will not actually delete the problem itself.   You can also build a topic introduction here.  An HTML editor is provided that gives you the ability to edit a page that will be shown within Mathspring to introduce the topic (a topicIntro).  These files get stored within the mscontent/topicIntros.   Most of the topic intros have been created with other tools like Dreamweaver.  You can upload an HTML file created with some other tool from here but the HTML content will not be displayed in the WYSISWYG HTML editor.

