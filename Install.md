### Debian/Ubuntu

```
sudo apt-get install apt-transport-https curl lsb-release gnupg
curl -1sLf https://dl.cloudsmith.io/public/bearwall/bearwall2/gpg.26EA35E7A5ED1FFE.key | sudo gpg --dearmor -o /usr/share/keyrings/bearwall2.gpg
echo "deb [signed-by=/usr/share/keyrings/bearwall2.gpg] https://dl.cloudsmith.io/public/bearwall/bearwall2/deb/$(lsb_release -is | awk '{print tolower($0)}') $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/bearwall2.list
sudo apt-get update
sudo apt-get install bearwall2
```

### From source

  1. Download the source code for the [latest release](https://github.com/bearwall-firewall/bearwall2/releases)
  2. Extract source code and cd into the directory.
  3. Install dependencies: `pandoc`, `make`
  4. Install bearwall by running: `sudo make install`