To install SFINCS on your computing system, you must first clone the repository.  This requires several steps:

1. Create an account on github.com, and sign in to github.
2. Go to your account settings page, by clicking the wrench icon on the top right.
3. Click on "SSH keys" on the left, and add an SSH key for the computer you wish to use. To do this, you may wish to read see the ["generating SSH keys"](https://help.github.com/articles/generating-ssh-keys) guide which is linked to from that page.
4. From a terminal command line in the computer you wish to use, enter `git clone git@github.com:landreman/sfincs.git` to download the repository.

Any time after you have cloned the repository in this way, you can download future updates to the code by entering `git pull` from any subdirectory within your local copy.

Once you have cloned the repository onto your computer, you can try [compiling the fortran versions](Compiling-the-fortran-versions).