###Clone the repo

`git clone -b development https://github.com/PeARSearch/PeARS.git`

`cd PeARS`


###Set up the development environment

You can use the provided script for automatic installation:
`$ python install.py`

In case the script fails, or you'd rather install things manually, follow the instructions below:

1. <b>Set up virtualenv</b>
    
    **Install pip using easy_install**

    `sudo easy_install pip`

    or some other way your distribution supports like:

    `sudo yum install python-pip`

    **Install virtualenv using pip**

    `sudo pip install virtualenv`

    **Create a new virtualenv for PeARS and activate it**


    `virtualenv pears_env && source pears_env/bin/activate`


2. <b>Install the build dependencies</b>

    >We recommend using pip for installation. In case you don't have this, look inside requirements.txt and install dependencies manually.

    `pip install -r requirements.txt`

3. <b>Get the semantic space</b>

   In the root directory of the repo, run

   `wget http://clic.cimec.unitn.it/~aurelie.herbelot/openvectors.dump.bz2`

   then

   `python uncompress_db.py openvectors.dump.bz2`

###Test the installation

First, test the indexer as per instructions [here](https://github.com/PeARSearch/PeARS/wiki/Indexing-with-PeARS).

To start the PeARS search instance, run

`python run.py`

Go to your browser and open 0.0.0.0:5000. You should see the start page of PeARS. You should be able to search the local history you've just indexed.
