# Mockups

The interface designs are based off social networks [twitter](https://twitter.com/), [facebook](https://www.facebook.com/), [ello](https://ello.co/), and code host [github](https://github.com/). The mockups are intended for author-type users.

## Index Page
The index page of the website
![Index page mockup](https://raw.githubusercontent.com/jsurya/cmput410-project-documents/master/home.jpg)
The page for signing in to the website
![Sign in page mockup](https://raw.githubusercontent.com/jsurya/cmput410-project-documents/master/sign-in.jpg)

### Relevant User Stories
#### Sign Up/ Sign In
> 
- As a server admin, I want to be able allow users to sign up but require my OK to finally be on my server [#32](https://github.com/CMPUT410W15/cmput410-project/issues/32)
- As an author, I want to feel safe about sharing images and posts with my friends – images should not publicly accessible without authentication. [#27](https://github.com/CMPUT410W15/cmput410-project/issues/27)

* New users can sign up for the dsn by filling in the registration form
* The Sign in page allows authors to authenticate and access private posts from other authors

## Main Page/Newsfeed
The main page displays the newsfeed, a live stream of posts from friends or followed authors
![Main page mockup](https://raw.githubusercontent.com/jsurya/cmput410-project-documents/master/main.jpg)
### Relevant User Stories
#### Newsfeed
>
- As an author, I want to post posts to my “stream” [#23](https://github.com/CMPUT410W15/cmput410-project/issues/23)
- As an author, I want to befriend local authors [#25](https://github.com/CMPUT410W15/cmput410-project/issues/25)
- As an author, I want to befriend remote authors [#26](https://github.com/CMPUT410W15/cmput410-project/issues/26)
- As an author, I want to comment on posts that I can access [#35](https://github.com/CMPUT410W15/cmput410-project/issues/35)
- As an author I should be able to browse the public posts of everyone [#40](https://github.com/CMPUT410W15/cmput410-project/issues/40)
- As an author I should be able to browse the posts of others depending on my status [#41](https://github.com/CMPUT410W15/cmput410-project/issues/41)
- As an author, my server will know about my friends [#37](https://github.com/CMPUT410W15/cmput410-project/issues/37)

* Local authors can be befriended by clicking the "person" icon at the corner of their post
* Remote authors can be befriended by clicking the "person" icon at the corner of their post
* Comments to posts can be added by clicking the "speech bubble" icon at the corner of the post. The icon will be absent for authors who do not have sufficient privileges to comment on the post
* Posts by friends are marked by a "person" icon with a check mark

## Posting Interface
Interface for creating posts
![Posting interface mockup](https://raw.githubusercontent.com/jsurya/cmput410-project-documents/master/post.jpg)
### Relevant User Stories
#### Posting
>
- As an author I want to make posts. [#6](https://github.com/CMPUT410W15/cmput410-project/issues/6)
- As an author, posts I create can link to images. [#7](https://github.com/CMPUT410W15/cmput410-project/issues/7)
- As an author, posts I make can be in simple plain text [#16](https://github.com/CMPUT410W15/cmput410-project/issues/16)
- As an author, posts I make can be in markdown [#17](https://github.com/CMPUT410W15/cmput410-project/issues/17)

* Images can be added by clicking the "paperclip" icon (attach) or the "photograph" icon (inline)
* Markdown entry mode can be toggled by clicking the "M+" icon
* The entry is published when the "Post" button is clicked 

#### Privacy
>
- As an author, posts I create be private to me [#9](https://github.com/CMPUT410W15/cmput410-project/issues/9)
- As an author, posts I create be private to another author [#10](https://github.com/CMPUT410W15/cmput410-project/issues/10)
- As an author, posts I create be private to my friends [#11](https://github.com/CMPUT410W15/cmput410-project/issues/11)
- As an author, posts I create be private to friends of friends [#12](https://github.com/CMPUT410W15/cmput410-project/issues/12)
- As an author, posts I create be private to only friends on my host [#13](https://github.com/CMPUT410W15/cmput410-project/issues/13)
- As an author, posts I create can be public [#14](https://github.com/CMPUT410W15/cmput410-project/issues/14)

* The privacy of the post can be modified by clicking the "globe" icon
* Icons representing the level of privacy are shown below:
![Privacy settings](https://raw.githubusercontent.com/jsurya/cmput410-project-documents/3d806760dfb0dcbc8cc37801af7a4e26ade054a6/privacy%20settings.jpg)

## Profile Page

The profile page for the authenticated author
![Profile page mockup](https://raw.githubusercontent.com/jsurya/cmput410-project-documents/master/my-profile.jpg)
### Relevant User Stories
#### Post and Profile Management
>
- As an author, I want to be able to use my web-browser to manage my profile [#29](https://github.com/CMPUT410W15/cmput410-project/29)
- As an author, I want to be able to use my web-browser to manage/author my posts [#30](https://github.com/CMPUT410W15/cmput410-project/issues/30)
- As an author, I want to delete my own posts. [#24](https://github.com/CMPUT410W15/cmput410-project/issues/24)
- As an author, I want to pull in my github activity to my “stream” [#22](https://github.com/CMPUT410W15/cmput410-project/issues/22)

* To manage the profile page, the settings can be accessed by clicking the "cog" button on the navigation bar
* Comments can be added to posts by clicking the "speech bubble" icon under the corresponding post
* The privacy/visibility of the post can be modified by clicking the "lock" icon under the corresponding post
* Posts can be deleted on by clicking the "trash can" icon under the corresponding post

## Friends
An author's list of friends
![Friends page mockup](https://raw.githubusercontent.com/jsurya/cmput410-project-documents/master/friends.jpg)
The profile page for an unrelated author
![Public profile mockup](https://raw.githubusercontent.com/jsurya/cmput410-project-documents/master/public-profile.jpg)
The profile page for a followed author
![Following profile mockup](https://raw.githubusercontent.com/jsurya/cmput410-project-documents/master/following-profile.jpg)
The profile page for a friended author
![Friend profile mockup](https://raw.githubusercontent.com/jsurya/cmput410-project-documents/master/friend-profile.jpg)
### Relevant User Stories
#### Friend Management
>
- As an author, I want un-befriend local and remote authors [#28](https://github.com/CMPUT410W15/cmput410-project/issues/28)
- As an author, I want to befriend local authors [#25](https://github.com/CMPUT410W15/cmput410-project/issues/25)
- As an author, I want to befriend remote authors [#26](https://github.com/CMPUT410W15/cmput410-project/issues/26)
- As an author, my server will know about my friends [#37](https://github.com/CMPUT410W15/cmput410-project/issues/37)
- As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend. [#38](https://github.com/CMPUT410W15/cmput410-project/issues/38)
- As an author, I want to know if I have friend requests. [#39](https://github.com/CMPUT410W15/cmput410-project/issues/39)

* Notifications for received friend requests and accepted friend requests are displayed on the side panel 
* Friend requests can accepted or rejected from the side panel or the requesting author's profile page
* Friend requests can be sent by clicking the "Send Friend Request" button on the profile page of another author
* Followed authors can be unfollowed by clicking the "Unfollow" button on their profile page 
* Other authors who are friends only appear in the Friends List after accepting a friend request or after the friend request has been accepted by the other author
