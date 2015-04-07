### General information of the use of AJAX: 

The AJAX used in this project was done with much inspiration from this tutorial (https://realpython.com/blog/python/django-and-ajax-form-submissions/) and it's corresponding github repository (https://github.com/realpython/django-form-fun). 

AJAX was used specifically in the stream pages (home.html and authorhome.html) for the addition of comments to posts and the deletion of author's posts. AJAX was used in these two circumstances to update the relevant portions of the webpage a viewer is using without requiring a page reload or refresh in order to do so.

### AJAX for commenting on posts:

To comment on posts, there is a javascript function inside both home.html and authorhome.html which detects whenever there is a click on the comment button. Upon a click of the comment button, there is an AJAX call which passes the post id and the comment (if any) to a view function called comment in posts.py. There are two possible outcomes here:
- If the comment is not an empty string (""), the comment is added to the post, the post is then saved (to update it) to the database and then the comment along with the name of the author is passed back to the webpage where it is added to the top of a list of comments. 

- If the comment is an empty string (""), the status code returned to the webpage is a 404 error (for simplicity) to indicate that an error has occurred. The user is then shown an alert saying 'An empty comment cannot be posted' which disappears in 3 seconds.

### AJAX for the deletion of author's posts:  

- To delete posts which an author has made, there is a javascript function inside both home.html and authorhome.html which detects whenever there is a click on the delete icon of a post. Upon a click of the delete button, there is an AJAX call which passes the post id to a view function called delete in posts.py. The post is then retrieved from the database, deleted and the post will disappear from sight on the webpage.