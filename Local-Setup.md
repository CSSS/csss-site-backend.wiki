To run the csss-site-backend locally, you'll want to install everything, load a test database, then serve over localhost. You can test things by making requests to localhost & checking that responses are valid. If you're on mac/linux this should work by default (TODO: micah pls test), if you're on windows you can do all of this in wsl.

Use the following steps to set things up:
```bash
# 0. setup a folder
mkdir csss-site-new
cd csss-site-new

# 1. clone this repo
git clone https://github.com/CSSS/csss-site-backend.git

# 2. get dependencies (we use python 3.11, but other versions might work...). Nothing wrong with compiling from source if your os version doesn't support python 3.11
sudo apt install python3.11 python3.11-venv -y # the default on debian 12 ()

# 3. create a python virtual environment (or just wing it)
python3.11 -m venv .venv
source .venv/bin/activate

# 4. install required python libraries
cd csss-site-backend
python3.11 -m pip install -r requirements.txt

# 5. run it?

```