# Settings

Following the principle of least privilege, this judge backend does NOT require root privilege. However, some privileged operations are required for the user to run the judge (default to "nobody", whose default group is "nogroup") but we do not directly grant root permission to it, while it is tempting.

Assuming you are using a typical GNU/Linux OS (apologize for being too ambiguous). You only need to configure them once.

* **Set resource limit for real-time (static) priority** \
  Add a line to the end of `/etc/security/limits.conf`.

  ```
  nobody hard rtprio 99
  ```

  https://serverfault.com/questions/487602/linux-etc-security-limits-conf-explanation

* **Permit some usage of `sudo`**
  * **Set up passwordless usage**
  * **Give permission to override "close from" settings**

  Assume you are `hojuser`, and you want to call `nobody` to run the task. **Append** the following lines to `/etc/sudoers` (As a good practice, use `visudo` to do this job):

  ```
  hojuser ALL=(nobody) NOPASSWD: ALL
  Defaults:hojuser closefrom_override 
  ```

# To deploy

0. Install dependencies: `pip install -r requirements.py`, and `apt install cgroup-tools protobuf-compiler`. Please run `protoc --version` to ensure that protobuf compiler is at least 3.6.0 ([why?](https://stackoverflow.com/questions/52785729/protoc-with-grpc-python-plugin-google-protobuf-any-proto-file-not-found/53789204#53789204)).
1. Compile and link a [customized nsjail](https://github.com/NeoHOJ/nsjail) `/nsjail` to the project directory.
2. Set up a `/testdata` folder to hold the test folder.
3. Set up a database. Configure the database connection in `config/config.toml`. Currently (and probably in a foreseeable future) it is MySQL.
4. Run `scripts/gen-proto.sh` to generate sources for protobuf.
5. Every time you are about to run the judge, set up the environment via `./judge-init.sh` (sill draft).

## Test

WIP

# * * Note * *

This judge is still in early development. This document is subject to big changes, and **this package is not ready for production**.
