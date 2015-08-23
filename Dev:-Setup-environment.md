## Vagga (Recommended)
#### Requirements
 - Linux

#### Steps
 1. Setup vagga http://vagga.readthedocs.org/en/latest/installation.html
 2. Clone this repo
 3. `# vagga setup`
 4. `# vagga run`
 5. Open `127.0.0.1:5000` in browser

## Vagga in Vaggrant (if you don't have Linux or have troubles setting Vagga up)
#### Requirements
 - VirtualBox

#### Steps
 1. Setup Vagrant https://docs.vagrantup.com/v2/installation/index.html
 2. Clone this repo
 3. `# vagrant up`
 4. `# vagrant ssh`
 5. `$ python manage.py runserver 0.0.0.0:5000`
 6. Open `127.0.0.1:5000` in browser on host machine

## VirtualEnv
#### Requirements

 - Python 3

#### Steps

 1. Clone this repo
 2. virtualenv venv && . venv/bin/activate
 3. pip install -r requirements.txt
 4. python manage.py migrate
 5. python manage.py runserver
