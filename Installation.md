The following description shows the minimal required steps to set up an ElectrumX node for Bitgreen with SSL.  
There are many ways to optimize this setup, which can be found in the official documentation.
 
# Setting up the Bitgreen Daemon
If not already done, install the [bitgreen wallet](https://github.com/bitgreen/bitgreen/releases).  
Create or edit the `bitgreen.conf` file (in `~/.bitgreen` on linux) and add _at least_ the following lines:

```
server=1
txindex=1
rpcallowip=127.0.0.1
rpcuser=<BITGREEN_RPC_USERNAME>
rpcpassword=<BITGREEN_RPC_PASSWORD>
```
Replace `<BITGREEN_RPC_USERNAME>` and `<BITGREEN_RPC_PASSWORD>` with secure values of your choice.  
Start or restart the daemon.


# Setting up ElectrumX for Bitgreen
Clone the repo, prepare the python virtual environment, install the dependencies and create a self-signed SSL certificate:

```
git clone https://github.com/bitgreen/electrumx
python3.7 -m venv venv
. venv/bin/activate
cd electrumx
pip install -r requirements.txt
git checkout altcoin
openssl req -newkey rsa:4096 -x509 -sha256 -days 3650 -nodes -out my-bitg-node.crt -keyout my-bitg-node.key
mkdir dbdir
```

Create a new bash script, e.g. called `run_electrumx.sh` with following content:

```
#!/bin/bash

export DB_DIRECTORY=dbdir
export DAEMON_URL=http://<BITGREEN_RPC_USERNAME>:<BITGREEN_RPC_PASSWORD>@localhost:9332/
export COIN=Bitgreen
export SERVICES=ssl://:50002
export REPORT_SERVICES=ssl://node1.electrum.bitg.org:50002
export SSL_CERTFILE=$(pwd)/my-bitg-node.crt
export SSL_KEYFILE=$(pwd)/my-bitg-node.key
export DONATION_ADDRESS="<YOUR_BITG_ADDRESS_FOR_DONATIONS>"

if [ $# -gt 0 ]
then
    case "$1" in
        --compact) ./electrumx_compact_history
            ;;
        --verbose) ./electrumx_server -v
            ;;
        *) ./electrumx_server
            ;;
    esac
    shift
else
    ./electrumx_server
fi
```

**Important:** Don't change the value of the `COIN` variable, as this is the selector of the coin to use for ElectrumX!  
  
Set `<BITGREEN_RPC_USERNAME>` and `<BITGREEN_RPC_PASSWORD>` to the values set in your `bitgreen.conf` file of your daemon.  
Set `<YOUR_BITG_ADDRESS_FOR_DONATIONS>` to a BITG address in your control to be able to receive donations from the community (this address is displayed in the electrum client when the client is connected to your ElectrumX node).  
With the `SERVICES` variable you can set the listen port.  

Make the script executable:
```
chmod +x ./run_electrumx.sh
```

# Running ElectrumX for Bitgreen
To run the ElectrumX follow these steps:
- Ensure the Bitgreen daemon is running and listening on RPC port 9332: `netstat -tlpen | grep bitgreen`
- Active the python virtual environment: `. venv/bin/activate`
- Change into the electrumx directory: `cd electrumx`
- Run `./run_electrumx.sh`

With increasing blockchain size the startup of the electrumx server can take up to multiple tens of minutes. So don't get impatient!

# Troubleshooting
ElectrumX only stores a specific amount of blockchain history. Sometimes this limit is exceeded.  
For this there is the compact history command which can be easily run with the `run_electrumx.sh` (first stop ElectrumX!):
```
./run_electrumx.sh --compact
```

# Official Documentation
For more details about the ElectrumX setup and configuration see the official documentation:  
- https://electrumx.readthedocs.io/en/latest/HOWTO.html
- https://electrumx.readthedocs.io/en/latest/environment.html#environment