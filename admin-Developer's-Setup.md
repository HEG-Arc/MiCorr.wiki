Virtual Machine
---------------

1. Download **Ubuntu 12.04 LTS** from http://www.ubuntu.com/download/desktop/thank-you?distro=desktop&bits=64&release=lts

2. Create a new VMWare virtual machine (20GB of HD in a single file) with the **easy install** tools

3. Change the default keyboard layout: ``System Settings -> Keyboard Layout -> French (Switzerland)``

4. Update your virtual machine (shortcut to launch a terminal **CTRL+ALT+T**)::

   $ sudo apt-get update
   $ sudo apt-get upgrade

5. You should probably restart your VM at this point

Oracle JRE
----------

Sadly PyCharm requires JRE and Oracle is not willing to contribute Debian packages...

1. Use the webupd8team installer::

   $ sudo add-apt-repository ppa:webupd8team/java
   $ sudo apt-get update
   $ sudo apt-get install oracle-java7-installer

2. Test your java installation::

   $ java -version

  ::

   java version "1.7.0_25"
   Java(TM) SE Runtime Environment (build 1.7.0_25-b15)
   Java HotSpot(TM) 64-Bit Server VM (build 23.25-b01, mixed mode)

PyCharm
-------

JetBrains PyCharm — Python IDE with complete set of tools for productive development with Python programming language. In addition, the IDE provides high-class capabilities for professional Web development with Django framework (from JetBRAINS' website).

1. Download **PyCharm 2.7** from http://download.jetbrains.com/python/pycharm-2.7.3.tar.gz and extract the files

2. Run ``pycharm.sh`` from the ``pycharm-2.7.3/bin`` directory

3. Select licence type, and set the Keymap scheme to **Default for Gnome**, select **Dracula** as IDE theme and Editor colors and fonts

4. Enter your password in order to setup the launcher

5. You are ready to work with PyCharm

Virtualenv
----------

Virtualenv provides a python virtual environment in order to keep python packages and versions in sync with the production environment.

1. Install virtualenv::

   $ sudo apt-get install python-virtualenv virtualenvwrapper

2. Create a new virtualenv::

   $ mkvirtualenv micorr

GitHub
------

The projects repository is hosted on GitHub. We use three branches: master, project (project administration) and gh-pages (for the documentation).

1. Install Git::

   $ sudo apt-get install git

2. Move to your ``projects`` directory::

   $ cd ~/Dev/projects

3. Clone the master branch::

   $ git clone https://github.com/HEG-Arc/MiCorr.git

4. Clone the project branch (project administration)::

   $ mkdir MiCorr-project
   $ git clone https://github.com/HEG-Arc/MiCorr.git -b project MiCorr-project

5. Clone the gh-pages branch (documentation)::

   $ mkdir MiCorr-docs
   $ git clone https://github.com/HEG-Arc/MiCorr.git -b gh-pages MiCorr-docs/html

Postactivate script
-------------------

In order to activate the virtualenv and move to the working directory, you can create a postactivation script.

1. Launch gedit and edit the ``.virtualenvs/micorr/bin/postactivate`` script (you need to add the correct database password, user, and name before saving)::

   #!/bin/bash
   # This hook is run after this virtualenv is activated.
   export DJANGO_DEBUG=True
   export DJANGO_SETTINGS_MODULE=micorr.settings.<LOCAL>
   export MICORR_SECRET_KEY=uhellomicorrx
   export MICORR_DATABASE_USER=<USER>
   export MICORR_DATABASE_PASSWORD=<PASSWD>
   export MICORR_DATABASE_NAME=<DB>
   micorr_root=<PATH_TO_DEV>/Micorr
   cd $micorr_root

2. Set your environment::

   $ workon micorr

3. You should now see something like::

   (micorr)dd@ubuntu:~/Dev/projects/MiCorr$

Requirements
------------

To install all requirements, you can use one of the file in the ``MiCorr/requirements`` folder.

1. Install the required Ubuntu packages::

   $ sudo apt-get install libpq-dev python-dev postgresql graphviz graphviz-dev

2. From the ``MiCorr`` directory, type (you have to lauch it from your *activated* virtualenv!)::

   $ pip install -r requirements/development.txt

Configure PyCharm
-----------------

1. Start PyCharm using the recently created menu shortcut

2. Select ``Open directory`` and open ``~/Dev/projects/MiCorr`` (that you previously cloned from GitHub)

3. We need to configure PyCharm to use our virtualenv and to detect that we are working on a Django project

   1. Django support is configured in ``File -> Settings -> Django support``, set the following parameters::
 
      [x] Enable Django Support

    ::

      Django project root:  /home/dd/Dev/projects/MiCorr/micorr
      Settings:             micorr/settings/local.py
      Manage scipt:         manage.py

   2. Virtualenv support is configured in ``File -> Settings -> Project Interpreters -> Python Interpreters``. Choose **+** to create a new **local** interpreter.

      Add the path to your virtualenv: ``~/Dev/.envs/micorr/bin/python`` and check ``Associate this virtual environment with current project``.

4. Create the run/debug configuration file ``Run -> Edit configurations...`` and the click the **\+** to add a new **Django server** configuration::

    Name: micorr
    Environment variables: (see folowing table)

   =========================== ========================
   Name                        Value
   =========================== ========================
   MICORR_DATABASE_PASSWORD    <PASSWD>
   DJANGO_SETTINGS_MODULE      micorr.settings.<LOCAL>
   =========================== ========================

5. Add a GitHub server in ``Tools -> Tasks & Contexts -> Configure Servers`` with the following configuration::

    Username:          GitHub_username
    Password:          GitHub_password
    Repository Author: MiCorr
    Repository:        MiCorr