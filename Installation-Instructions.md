I would _not_ advise installing right now as I'm still working on it - but, if you do want to, here's how.

Install git

Clone to your system

Place the script wherever you'd like (I have it in /home) as right now, the script outputs the CSV file _in the same directory_.  Please note - there is currently a bug where the script outputs an outdated log in `/home` and the current log in `/`

Make sure you have the required dependencies (see [dependencies](https://github.com/echodaniel/asterisk-concurrent-calls/wiki/Dependencies) page) to run it.


To make sure it's running -

`Systemctl enable concalls.service`

`systemctl status concalls.service`

`screen -r` (Ctrl+A+D to safely detach and leave everything running)