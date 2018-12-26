## PicasaWeb and GooglePhotos

First, you need to login to the [Google Developer Console](https://console.developers.google.com/apis/dashboard)
![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step1.png)
Next, you click on `Create Project` in the top-right area of the screen. 

![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step3.png)
On this page you name your new project. For this purpose of this guide, we'll call it `Photoframe`. After entering this into `Project Name *`, click `CREATE`

![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step4.png)
At the top of this page (on the left) you can now see your project name, Time to active the API we need to use. Click on `ENABLE APIS AND SERVICES`.

![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step5.png)
Here we simply enter `photos` into the search box in the middle of the page and hit enter.

![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step6.png)
Our API is called `Photos Library API` so click on that one (middle left side)

![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step7.png)
All to do here is click `ENABLE` and wait

![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step8.png)
We're back again to the dashboard but now it's more crowded. Do *NOT* follow the suggestion on-screen, instead click on `Credentials` on the menu bar to your left.

![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step9.png)
Here we want to click on `OAuth Consent Screen` in the middle top.

![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step10.png)
Time to fill out what we need, in the `Application name` field, we need to provide a name, for the purpose of this guide we will call it `Photoframe`. Next, scroll down the page...

![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step11.png)
...and add `sensenet.nu` to the `Authorized domains`. Don't forget to hit enter so it moves into the list above the input box. Once this is done, press `Save`.

![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step12.png)
You should be back on the `Credentials` tab but if not, click it so you see this screen. Next, click `Create credentials` and select `OAuth client ID` from the list.

![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step13.png)
Start by selecting `Web application` and then proceed to enter `Photoframe` into the `Name` field. We also enter `https://photoframe.sensenet.nu` into the `Authorized redirect URIs`. 

_*MAKE SURE THIS IS VERBATIM AND CONTAINS NO EXTRA SPACES, OR YOU WILL HAVE TO REDO THIS SECTION*_

Finally, click `Create`

![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step14.png)
This screen can just be dismissed by clicking `OK`

![](https://raw.githubusercontent.com/mrworf/photoframe/master/static/img/google-auth/step15.png)
Click the down arrow with a line on the right-most part of the screen associated with our `Photoframe` entry. This will prompt you to download a `.json` file. 

This is your authorization file which photoframe needs when using either GooglePhotos or PicasaWeb. 

It's enough to do this ONCE, the file can be reused as long as you wish to access your google photos. If you have multiple google accounts, you'll need to create one authorization file PER account and add multiple instances of the photo provider with different JSON files.

The use of `Photoframe` as names in this guide is optional and can be replaced with what you deem necessary.