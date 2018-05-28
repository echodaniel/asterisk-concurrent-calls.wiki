Here's the list of the dependencies I used for this service. I'll update this as I go along.
<br>
<br>
<br>
**Logrotate** | used for tri-monthly rotation of logs. Should already be installed on your system. If not, see [this](https://www.tecmint.com/install-logrotate-to-manage-log-rotation-in-linux/)

`yum update && yum install logrotate`

`logrotate -d dry-run-your-logname`