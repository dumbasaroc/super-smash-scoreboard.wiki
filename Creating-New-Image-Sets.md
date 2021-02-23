# Creating Custom Images Sets

As of version 0.0.6b, it is much easier to create custom image sets (like the default one that has Smash Ultimate Full Art portraits) to customize your Smash Scoreboard experience even further. This page details how to lay out your image set folder, what to put in it, and naming conventions.

**NOTE - Before starting, please check out this ~~link~~ **(Not available yet, currently all the official character sets are in the newest release of the project already!)** in case the image set you wanted to make is supported out of the box by Smash Scoreboard. If so, download links to these sets can be found on that page. Once downloaded and extracted, skip to <a href="https://github.com/PSMusicalRoc/SmashScoreboard/wiki/Creating-New-Image-Sets/_edit#step-4-placing-the-project-folder-into-the-correct-location">step 4</a> of this tutorial to learn how to install them.**

---

## Step 1) Create a Project Folder and Make Sure You Have Your Images

The very first step is to get everything set up. This includes making a Project folder and having your images at the ready. To showcase this, I'll be demoing this procedure with the (likely already released) <a>Melee CSP Image Set</a> that I'm currently working on completing.

First, create a folder. Anywhere will do for now, but to simplify things, I'll be putting it in the `res/ImageCache` folder, where it will later be installed. You can call this folder whatever you want, but I would be as descriptive as possible, as this name will be the one you'll pick from the Smash Scoreboard Menu when you turn on the program. Here's mine:

![]("https://github.com/PSMusicalRoc/SmashScoreboard/tree/master/wikiImages/customSets/initFolder.PNG")

You don't have to have anything inside this folder yet. Just keep in mind that this is the root directory of the image set.

I also would recommend having the images you want to include in the set at the ready, if not already inside the project's root directory. Again, this is not a requirement, but is highly recommended.

---

## Step 2) Creating the Character Folders

The next step is to begin creating the Character Folders. What these do is hold the image files so that the program can load them at startup. These folders are basically represented by the headers in Smash Scoreboard:

![]("https://github.com/PSMusicalRoc/SmashScoreboard/tree/master/wikiImages/customSets/headers.PNG")

Yeah, those ones.

For this particular tutorial, I'll be implementing Donkey Kong into the Melee set. Here I've created a folder called `Donkey Kong`:

![]("https://github.com/PSMusicalRoc/SmashScoreboard/tree/master/wikiImages/customSets/creatingFolders.PNG")

Keep in mind what that folder is called. You'll need that particular string for the next steps. For me, that string is `Donkey Kong`.

----

## Step 3: Adding the Images to their Folders

Here's the part we've all been waiting for: now we get to move the images around!

You should by this point have some images and a folder where they should go into. Mine are a `Donkey Kong` folder and 5 `PNG` files containing Donkey Kong's Melee Alternate Costumes.

A few things to note about this step:

1) Only PNG files are allowed at the moment. I hope to include JPG files at some point, but for now, PNG only.
2) There can only be 99 images per character. If I have 100 skins for Donkey Kong (somehow!) I would have to choose one to remove. 99 is the hard limit, and it's unlikely that this will be changed, unless it is really necessary.

Here's what my images and character folder look like:

![]("https://github.com/PSMusicalRoc/SmashScoreboard/tree/master/wikiImages/customSets/monkyFolder.PNG")

Now I need to put them in order. I want them to go:

1) Normal Donkey Kong
2) Black Donkey Kong
3) Red Donkey Kong
4) Blue Donkey Kong
5) Green Donkey Kong

..just like they were in Melee. Here's where the naming convention comes in handy. The naming goes like this:

`{CharacterFolderName}_{Number}.png`

..where `{CharacterFolderName}` is replaced by whatever we called our Character Folder (in my case, `Donkey Kong`), and where `{Number}` is the index of that image (ie. do you want it to go first, second, etc...)

**NOTE - The number, if it's less than 9, must have a 0 in front of it. For example, the first Donkey Kong would be `Donkey Kong_01.png`, not `Donkey Kong_1.png`**

### Quick Walkthrough

Let's walk through this together:

1) I want Brown DK to go first, so I change `Donkey Kong.png` to `Donkey Kong_01.png`.

**NOTE - There must ALWAYS be a `{CharacterFolderName}_01.png` if you want that character folder to load. If there isn't one, the program skips over that character.**

2) Next up is Black DK, so since he's the second one, we change `Black Donkey Kong.png` to `Donkey Kong_02.png`.

(From here, the logic is somewhat straightforward, so I'll only be listing the originial filename, and what it becomes under this naming scheme.)

3) `Red Donkey Kong.png` -> `Donkey Kong_03.png`
4) `Blue Donkey Kong.png` -> `Donkey Kong_04.png`
5) `Green Monkey.png` -> `Donkey Kong_05.png`

### Check-in Time

By now, our directory looks something like this:

![]("https://github.com/PSMusicalRoc/SmashScoreboard/tree/master/readmeImages/customSets/finishedMonkyFolder.PNG")

### Last Image Moving Step

The last thing we need to do is to move all these image files into the Character Folder. For me, I'll move all 5 Donkey Kongs into the `Donkey Kong` directory. The character is now complete!

---

## Step 4: Placing the Project Folder into the Correct Location

The final thing we have to do before we test this project is to move it into the `res/ImageCache/` folder inside Smash Scoreboard. If you remember, mine is already there, so I don't need to worry about it. However, if your project is NOT in that directory, please put it there now. Here's a picture of my `res/ImageCache/` directory with my project in it:

![]("https://github.com/PSMusicalRoc/SmashScoreboard/tree/master/readmeImages/customSets/finishedImageCache.PNG")

All we need to do now is to load up our set and see if it worked!

---

## Step 5: Test it out!

Turn on Smash Scoreboard and load in your image set. When it finished initializing your image set, you should see your newly added character(s)!

![]("https://github.com/PSMusicalRoc/SmashScoreboard/tree/master/readmeImages/customSets/loadingScreen.PNG")

**SUCCESS!**

![]("https://github.com/PSMusicalRoc/SmashScoreboard/tree/master/readmeImages/customSets/success.PNG")