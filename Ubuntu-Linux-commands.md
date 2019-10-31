sudo pkill -f ros


ps -u -f PID


sudo kill -9 PID



1. For PIP Installation:

•	sudo pip2 install PACKAGENAME --proxy https://USERNAME:PASSWORD@gf-proxy.gf-world.com:8080/     for Python2.7

•	sudo pip3 install PACKAGENAME --proxy https://USERNAME:PASSWORD@gf-proxy.gf-world.com:8080/     for Python3.5

Example:

•	sudo pip2 install pandas --proxy https://USERNAME:YourPassword@gf-proxy.gf-world.com:8080/

2. For apt-get Installation

•	sudo http_proxy=http://USERNAME:PASSWORD@gf-proxy.gf-world.com:8080/ apt-get install PACKAGENAME

    Example:

•	sudo http_proxy=http://USERNAME:YOURPASSWORD@gf-proxy.gf-world.com:8080/ apt-get install tensorrt

•	sudo http_proxy=http://USERNAME:YOURPASSWORD@gf-proxy.gf-world.com:8080/ apt-get update


conda proxy setup:


channels:
  - defaults
  - conda-forge
show_channel_urls: true
allow_other_channels: true

use_pip: true

proxy_servers:

  http: http://USERNAME:YOURPASSWORD@149.238.224.16:8080

  https: http://USERNAME:YOURPASSWORD@149.238.224.16:8080


for @ use %40



