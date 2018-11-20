## Step 1

Create a file with the name of the custom git command you want prefixed with 'git' and using dashes. For example if you want to create a command 'git publish-website' you need to create a file `git-publish-website`. You need to save this in your path (run `echo $PATH` to see your machines path)

## Step 2

Add the script to the file. Here is an example that runs some specs and then deploys the site to a GitHub page:

    #!/bin/bash
    # Usage: git publish-website
    # Run the specs first
    rspec

    # Only if they pass, can we deploy to production
    if [ $? -ne 0 ]; then
      echo
      echo "*** Halting deploy due to spec fail ***"
      echo
    else
      echo
      echo "*** Specs pass so commencing deployment ***"
      echo
      git branch -D master
      git checkout -b master
      git filter-branch --subdirectory-filter _site/ -f
      git checkout source
      git push --all origin
    fi


## Step 3

Make the file executable by executing the following `chmod +x /usr/bin/git-publish-website`

## Step 4

Now the fun part! Run the command!

TELL US HOW TO MAKE A FILE MY DUDE