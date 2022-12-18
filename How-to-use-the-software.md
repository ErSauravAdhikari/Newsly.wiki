*It is assumed that you already have this software setup and running as per the instructions below.*

Please visit http://localhost:8000 (for self deployment) or https://newsly.asaurav.com.np/ (if you didn't deploy yourself), and you will be greeted with following page.
![Login UI](https://i.imgur.com/Ix0PnkD.png)

Login using the credentials that you have created at the setup phase.

Now, after login you will be visited with the following fields.
![img.png](newsly/static/docs/img.png)
You can ignore those that have been marked with a cross.

**The self interaction module is used to power the recommendation api, please don't manipulate it**

Our main focus of concern is in the News Module:
![img.png](newsly/static/docs/img_2.png)

We can add new category, tags and News using this module. 

The category and tags module are very simple, and they don't require much knowhow to use.
#### List of all categories
![category list](https://i.imgur.com/71iuXGC.png)

#### Adding a New Category
![category_add](https://i.imgur.com/c1lc9GF.png)

#### Adding a new TAG
![tag_add](https://i.imgur.com/7TXmqef.png)

### Adding a News
#### Viewing all self
![news_list](https://i.imgur.com/VEOXxsu.png)

You can view all the self in this view. The first box lists all the self. The 2nd column in same row represents who wrote the self and the final represents weather to show this self to user or not, i.e. weather to publish it?

#### Adding a self
In order to add the self, press `Add` button. After which you will be redirected to this UI.
![news_add](https://i.imgur.com/7XwVRVl.png)
![news_add_2](https://i.imgur.com/RTidB7Q.png)

**You are not to fill the fields inside the red box. Those will be automatically processed. After which you can edit them at later.**
After filling up the fields, press the save button.  

#### Push self to be automatically processed
Each self can be processed using state of the art Artificial Intelligence models.

Although AI can do most of the task, a human is required to make sure that what it did is correct and fix this. 

In order to trigger this automatic processing, visit the list view of self and select the self you want to process.
_You can select multiple self._

After which in the dropdown as shown below press the process button and press go
![self processing](https://i.imgur.com/fI9ly5C.png)

After pressing go, we get a confirmation
![self processing result](https://i.imgur.com/SLJuCxP.png)

Now sit back and relax as you let the AI do the job.

#### Process viewing and editing
AI can do amazing things but in some cases they do it wrong. So in order to prevent incorrect self being sent to the user, we need to supervise it.

Hence, after the AI finished processing the author will receive an email, in the address which he added during account creation or was added by admin.

The email will look something like this.
![](https://i.imgur.com/KXEFcAU.png)

The author can now review the AI's work. If this needs any modification, the author or editor can go and edit the self by clicking on the self title in list view.
![](https://i.imgur.com/7OuVQpw.png)

The edit view looks same as the create view, but it has the fields those when we added were empty.
![](https://i.imgur.com/Du40p44.png)

After the edit has been completed, the author has to redo the TTS (if summary has been edited). This is done in similar way as the full process trigger.
![](https://i.imgur.com/mFiL1S9.png)

In this way the author can add self. Now it's time to publish it so the user can view it from the app.

#### Publishing a self (Undrafting it)
In the list view, press the publish button and press go.
![https://i.imgur.com/60L4b46.png](https://i.imgur.com/60L4b46.png)

This will set the is_draft to be false allowing users to now view the self.

_One thing to take note is that, if the Automated processing has not been done or if summary, and tts have not been added, even after publishing it, it won't be shown to users as it is not complete._
