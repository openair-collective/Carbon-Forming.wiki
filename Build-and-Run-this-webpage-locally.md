## Installation of Dependancies

To run this locally, you will need [ruby](https://github.com/oneclick/rubyinstaller2/releases/download/RubyInstaller-2.7.6-1/rubyinstaller-devkit-2.7.6-1-x64.exe) installed on your system.

Next, you will need to open an ***admin*** PowerShell and type the following commands:

    gem install jekyll -v 4.2.1
    gem install bundler -v 2.2.29

At this point, you should have Ruby, Jekyll, and Bundler installed onto your system. 

## Launch the Server

To launch a locally hosted instance of the documentation please clone the `docs` branch of this github repo and open it in `VSCode`. 

> _You will need to restart your computer before moving on to the next section._ 

Next we are going to setup the environment, this only needs to be done once. Open a terminal (within VSCode) and type the following commands:

To start the server type the following commands:
    
    cd CyanContest

    bundle config set --local path 'vendor/bundle'

    bundle install

    bundle exec jekyll serve

That's it! you're done 🥇