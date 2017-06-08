Telnet to your camera, using [putty.exe](http://www.putty.org/) or other client.

    telnet "your camera IP ex: 192.168.1.1"

**once in Telnet**

#cd /tmp/hd1/test/scripts/

#./copy_to_ftp.sh

**to view the processes**

#ps -w | grep sh

go check your ftp to see video uploaded, ftp log locate in /tmp/hd1/copy_ftp.txt

![Telnet](https://user-images.githubusercontent.com/13682268/26906256-e081e434-4ba0-11e7-9aa0-c80c3d958222.png)
![View Process](https://user-images.githubusercontent.com/13682268/26906211-873e43f4-4ba0-11e7-9c94-4e2090f08b51.png)


