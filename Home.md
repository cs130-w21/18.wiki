# User Manual

* Provide a link to your user story formatted in the wiki of your Github repository
* The wiki uses a combination of description text and (latest) screenshots to explain how your application works for your expected types of users
* Add a section for describing how to install / deploy your application
* The rest of the sections should describe how they can use the app (steps augmented with pictures)
* Aim to enable your TA to follow your description in running and using your application.

## Overview
Musaic is a website that allows one to generate custom playlists that align with certain moods for users. The main functionality our users are able to exercise are the following:
* Generate custom playlists through a questionnaire - the playlists will be different per user because the playlist generation process takes into consideration each user's listening history.
* While creating the aforementioned custom playlists, one is able to also create custom moods that can generate custom playlists for various users.

## Deployment

Deployment is done via Travis CI. As mentioned before, builds are not meant to be done manually (in a local environment). Travis CI creates a build and tests it whenever a commit is pushed onto any backend branch. See [the Travis build script](./.travis.yml) for more information on the specification of the test job (under the `jobs` action). 

Whenever a commit is pushed onto be/master (and the testing job succeeds without error) the build is deployed to our Heroku staging dyno. Whenever a **tagged** commit is pushed to the repo (need not be just be/master) that commit is built and deployed to production. So, care must be taken to only tag commits on be/master, to prevent unstaged, untested code from being deployed to production. See [the Travis build script](./.travis.yml) for more information on deployment (under the `deploy` action).

### Installation
* First, you will require a local version of our codebase. `git clone` this repository to your local computer.
* Second, you will need to install the required software packages, languages, frameworks, etc in order to ensure that you can successfully run the code and the tests.
  * Python3 must be installed on your local computer. To test whether python3 is installed, you can try typing `python3` into your terminal. If the language is properly installed and accessible on your machine, the terminal will now be ready to receive Python input. If not, there will be an error message (most likely that this command is unrecognized) and you will need to install python3. You can install python3 using [this link](https://www.python.org/downloads/). The team recommends installing Python 3.6 or above and does not guarantee that any Python versions below 3.6 will work smoothly.
  * One can run `pip install requirements.txt` from the base directory in order to install all required packages at the acceptable versions.


### Deployment
* deployment
* more deployment

## Usage
Don't feel like deploying our code yourself? That's okay, dear reader - you can check out the final version of Musaic at [this link!](https://test-fe-130.herokuapp.com/)

As a reminder, there are several key pieces of functionality our website offers (all of which contribute to why we're amazing and you should definitely use our product). 
1. You can create custom playlists tuned to your current mood!
2. You can create moods that capture certain emotional states or whatnot that others can then use to generate their own custom playlists based on your mood!
3. You can create custom playlists based on others' moods!

This section of the documentation will go over the various steps the user can take to explore all of Musaic's marvelous capabilities.

### Logging In
One must log in with their Spotify account before being able to do any of our functionality. This is necessary so that we can customize the playlists we generated based on what *you* like. Don't worry; we don't believe in selling data. (Plus, Google already knows everything about you so why would they pay us money to affirm what they're already aware of?)
