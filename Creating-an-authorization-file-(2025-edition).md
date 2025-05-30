# Login to Google Cloud

Go to https://console.cloud.google.com and login using your regular google account, specifically the one you have your photo albums in.

# Create a new project

Click the project button in the top bar

![image](https://github.com/user-attachments/assets/743c2ee8-eb98-4b41-9c94-74c4f09add5e)

In the dialog that opens, click on "New project"

![image](https://github.com/user-attachments/assets/444c46ee-9830-4b46-bab3-c13b88c396f9)

Name your project, for example "Photoframe" and click "Create"

![image](https://github.com/user-attachments/assets/7f4f658d-ffcb-432d-bb04-25b1cdec41a4)

The screen will change and a popup in the right corner will show that google is processing your request

![image](https://github.com/user-attachments/assets/7b0f2d0a-0c41-43e7-bb1a-6530745001ac)

When done, select the project by clicking "Select Project"

# Creating credentials

First confirm that the top bar shows that your project is selected

![image](https://github.com/user-attachments/assets/d5f510ed-a851-4bfe-96d0-03d83ae7ef4f)

Next click on the "hamburger" menu (the three horizontal lines in the top left corner) which will open up a menu, in this menu, pick APIs & Services > Enabled APIs & services

![image](https://github.com/user-attachments/assets/f32e3d17-dfe6-44f7-b7a7-0f843c6a3c14)

In the new screen, click "Enable APIs and services"

![image](https://github.com/user-attachments/assets/5fee3985-4c48-4cea-9a30-45719ac2184a)

Type "Photos" in the search box and hit enter, next click the "Google Photos Library API".

![image](https://github.com/user-attachments/assets/d2c90ff2-b491-407d-96d3-d5a1c850b64a)

In the new screen, click "Enable" to turn on the API

![image](https://github.com/user-attachments/assets/8131cfcc-c8b4-49b8-8e75-3d2093ef5124)

Now that we have added the API, click on "OAuth consent screen"

![image](https://github.com/user-attachments/assets/479efd15-45e8-40ce-98b7-f49ce4d27e85)

This will (these days) take you to a new view called "Google Auth Platform / Overview" and you now need to click on "Get started" in the middle of the screen.

![image](https://github.com/user-attachments/assets/464d3f30-2cf0-4b01-9371-2adcd06b11b0)

This will lead you to a wizard which needs to be filled in. In the "App name", pick whatever you want, I'd recommend "Photoframe". In the "User support email", select your google email from the dropdown.

Once you do, the "Next" button will light up and you can click it.

The next step is important, you need to select the audience. Unless you're paying for Google Workspace, you can only pick "External", which is what we'll do in this guide :wink: 

After selecting that, click "Next" again.

At this point, you must provide another email, this is a contact email if google needs to get hold of you. I'd recommend using the same email as above (ie, your gmail address) and click on "Next".

Finally, you need to agree to Google API Services: User Data Policy. Once you've read and understood it, of course :wink: .

Check the box and click "Continue" which will now let you click "Create". Please do so.

![image](https://github.com/user-attachments/assets/525d3ca8-4b0e-40ec-bca5-0a40cc65ab5d)

This drops you back in the Overview, from which you can now click "Create OAuth client".

![image](https://github.com/user-attachments/assets/de5c1a5f-129b-4fd3-bcd6-119cc76d4ff7)

On the new screen, click the "Application type" dropdown box and pick "Web application".

![image](https://github.com/user-attachments/assets/faf99656-9002-4941-8122-ef9156dd0f66)

This will bring up additional fields, I'd recommend naming this credential something like "Photoframe", if you use multiple photoframes, you*MUST* create additional client IDs, you *CANNOT* reuse a client ID between two frames, it will cause a conflict and in the end, only ONE frame will work properly.

I cannot stress this enough, *ONE CREDENTIAL PER FRAME*

You also need to add an "Authorized redirect URIs" entry, set to point to `https://photoframe.sensenet.nu`. This is what makes OAuth2.0 work, you can read more about how that is and what photoframe.sensenet.nu does. 

In the end, your screen should look something like this:

![image](https://github.com/user-attachments/assets/7bbc414b-d782-4141-a877-9f13ce6f04a7)

Click on "Create" and you'll see this dialog (don't worry, this is only for demo purposes, this ID doesn't exist anymore).

![image](https://github.com/user-attachments/assets/8e2c28f5-678c-441c-8452-93330c8404d7)

Click on "Download JSON" to get your authorization file.

But we're *not* done yet.

# Setting the OAuth scope

A neat thing with OAuth is that you can decide on how much access a set of credentials will have. And we need to ensure we give the correct access to the frame.

If you still have the popup with the Client ID from the previous step, click on "OK" to dismiss it.

Next, click on "Data Access"

![image](https://github.com/user-attachments/assets/6fb6e004-fc29-4482-bd6a-098a00fe725d)

On the new screen, click on "Add or remove scopes"

![image](https://github.com/user-attachments/assets/fd6aa379-0a9c-4d7a-bd55-360badb7f853)

The one scope we need is called `../auth/photoslibrary.readonly`. Select that and click "Update" (use the Filter to quickly find the photo library scopes).

![image](https://github.com/user-attachments/assets/f4333942-16cc-458f-a308-9a856f490320)

Now you should have ONE entry under "Your sensitive scopes" that says `../auth/photoslibrary.readonly`. If you do, click "Save".

![image](https://github.com/user-attachments/assets/74f1542a-c9e7-4199-8a81-de79e45aefb4)

# Setting the audience

Almost done, we also need to assign WHO can use this app, so let's click on "Audience".

![image](https://github.com/user-attachments/assets/0eb1bf78-d6b1-4f92-b9f3-4e42498bf015)

Next, click on "Add users" in the middle of the screen.

![image](https://github.com/user-attachments/assets/77b6b201-1440-45f6-87fb-6e43b5857234)

And on the new dialog, add your own google email address and click "Save"

Now you should have ONE user who is allowed to use the app.

![image](https://github.com/user-attachments/assets/62830952-d617-4b67-867e-fa273a1122ae)

At this point, you're done.

# Linking the photoframe using the authorization file

Go to your photoframe's address on your local network and add a new "Google Photos" provider.

![image](https://github.com/user-attachments/assets/5f442804-a3d7-4763-b23b-6874cb9573f1)

Give it a good name (or just accept the default) and click "OK"

Now, let's authorize it

![image](https://github.com/user-attachments/assets/03cf48ce-4370-4350-9dbb-d2c7826cdb9e)

In the file dialog that opens, pick the downloaded JSON file from prior steps and click "Open" (or similar) to continue.

![image](https://github.com/user-attachments/assets/9b3475f9-49fe-49e1-be86-f9801716e48c)

You're now taken to a new dialog (from Google) that asks you to pick a google account before continuing to "sensenet.nu". Pick the account with the photos you want (and that you just added as an audience).

![image](https://github.com/user-attachments/assets/2198b137-e38c-4996-a307-a1a96681f31c)

You'll get a fat warning that "Google hasn't verified this app" which is fine, we just created it and are the only users, so click "Continue"

![image](https://github.com/user-attachments/assets/525cba7e-3af7-452a-86a9-4a581ef267e9)

You get another warning screen about "sensenet.nu wants to access to your Google Account". This is actually not, strictly speaking, true. This is the https://photoframe.sensenet.nu service which essentially acts as a bridge so we can perform OAuth with your frame. Click "Continue".

![image](https://github.com/user-attachments/assets/a9bb5b51-ad69-4cbc-b743-48ee09c8669b)

For the eagle eyed ones around us, they'll notice that we very briefly landed on "photoframe.sensenet.nu" with a very long URL, this is the transfer of information needed for OAuth. What photoframe.sensenet.nu does is redirecting your browser back to your frame, passing on the OAuth secret so your frame now has access to Google Photos. 

photoalbum.sensenet.nu only records the local IP of your frame for 10min to allow this redirect to happen, everything else is ignored.

At this point, you should see this in the photoframe.

![image](https://github.com/user-attachments/assets/b1854334-4d21-487b-b8dd-3a238b4ae9ea)

Test that the link works by typing the name of the an album *that you own, you cannot use albums shared with you, only albums you've created* (new restriction from Google which took effect March of 2025). The GooglePhotos provider is case insensitive.

Once the frame confirms that the album exists, it will update to reflect this and also start pulling photos

![image](https://github.com/user-attachments/assets/8fc19455-0409-4e82-a0e7-b77d6fcfdb49)





