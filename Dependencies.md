Here's the list of the dependencies I used for this service. I'll update this as I go along.
<br>
<br>
<br>
**Logrotate** | used for tri-monthly rotation of logs. Should already be installed on your system. If not, see [this](https://www.tecmint.com/install-logrotate-to-manage-log-rotation-in-linux/)

`yum update && yum install logrotate`

`logrotate -d dry-run-your-logname`

<br>

**Gnumeric** | used for conversion of CSV to XLSX - official repo [here](https://centos.pkgs.org/7/lux/gnumeric-1.10.10-2.el7.lux.1.x86_64.rpm.html)

`wget http://repo.iotti.biz/CentOS/7/noarch/lux-release-7-1.noarch.rpm`

`rpm -Uvh lux-release-7-1.noarch.rpm`

`yum install gnumeric`