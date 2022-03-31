Steps

1. Create an account in Heroku
2. Install Heroku CLI ([https://devcenter.heroku.com/articles/heroku-cli#download-and-install](https://devcenter.heroku.com/articles/heroku-cli#download-and-install))
3. For Heroku to be able to run our application like it should, we need to define a set of processes/commands that it should run beforehand. These commands are located in the Procfile:
    
    so create a Procfile
    
    $ touch Procfile
     add the line 
    
    web: gunicorn app:app
    
4. pip freeze > requirements.txt
5. git init() the repository → git add . → git commit -m “message”
6. heroku login
7. heroku create → creates an app
8. heroku rename “newname” → If you wish to rename the url of the app
9. git push heroku master (see * for possible issues)


**Remember**:

From Stackoverflow

According to [https://github.com/pypa/pip/issues/4022](https://github.com/pypa/pip/issues/4022),
 this is a bug resulting from Ubuntu providing incorrect metadata to pip. So, no there does not seem to be a good reason for this behavior. I
 filed a follow-up bug with Ubuntu. [https://bugs.launchpad.net/ubuntu/+source/python-pip/+bug/1635463](https://bugs.launchpad.net/ubuntu/+source/python-pip/+bug/1635463)

To back up the previous answer, it should be safe to remove that line from your requirements.txt. Here is an example Make file stanza that 
safely freezes your package list (drop in your Makefile and run with `make freeze`):

```
freeze:
    pip freeze | grep -v "pkg-resources" > requirements.txt

```