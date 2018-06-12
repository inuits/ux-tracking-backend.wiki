## Cloning and running
You can clone the repo, install the requirements using `requirements.txt` 
```bash
git clone https://github.com/inuits/ux-tracking-backend.git
cd ux-tracking-backend
pip install -r requirements.txt
```

Copy the dist config from `config/config.yml.dist` to `config/config.yml` and edit according to your settings.
```yaml
elasticsearch:
  host: localhost
  port: 9200

keys:
  - name: applicationOne
    key: keyOne
  - name: applicationTwo
    key: keyTwo

jwt_secret_key: your_jwt_secret_key_here
```

finally run it with 
```bash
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
