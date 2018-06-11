## Cloning and running
You can clone the repo, install the requirements using `requirements.txt` and run it with `python run.py`
```bash
git clone https://github.com/inuits/ux-tracking-backend.git
cd ux-tracking-backend
pip install -r requirements.txt
python run.py
```

## Package it
If you want to package the script, simply install pyinstaller by running
```
pip install pyinstaller
```
After that, execute the `package.sh` script and your standalone should appear.  
To run it: 
```bash
dist/ux-tracking-backend
```
or move the executable to a place of choice.

> This script runs on localhost:5000 by default and uses ssl.

## SSL
Ux-tracking-backend tries to run on SSL. In order to do so, it needs some keys.
To generate self-signed keys:
```bash
openssl req -x509 -newkey rsa:4096 -nodes -out cert.pem -keyout key.pem -days 365
```

Place them in the same directory as the executable under a folder named `keys`.
```
.
├── keys
│   ├── cert.pem
│   └── key.pem
└── ux-tracking-backend
```
