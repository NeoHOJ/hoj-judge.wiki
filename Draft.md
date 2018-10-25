# Settings

Following the principle of least privilege, this judge backend does NOT require root privilege. However, some administrative tasks are required for the user to run the judge (default to "nobody"/"nogroup"). Assuming you are using a typical GNU/Linux OS (apologize for being too ambiguous). You only need to configure them once.

* **Set resource limit for real-time (static) priority**
* **Set up passwordless usage of `sudo`**
* **Give permission to override "close from" settings of `sudo`**

# To deploy

0. Install dependencies: `pip install -r requirements.py`.
1. Compile and link a [customized nsjail](https://github.com/NeoHOJ/nsjail) `/nsjail` to the project directory.
2. Set up a `/testdata` folder to hold the test folder.
3. Set up a database. Configure the database connection in `hoj_judge/settings.py`. Currently (and probably in a foreseeable future) it is MySQL.

## Test

WIP

# * * Note * *

This judge is still in early development. This document is subject to big changes, and **this package is not ready for production**.
