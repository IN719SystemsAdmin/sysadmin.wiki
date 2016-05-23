## Preparing Debian Packages

[Lab 3.2: Debian Packages](http://rt.micro-agents.net/rt/Ticket/Display.html?id=165)

**Preparing the Package:**

1. Install executable file under ``` /usr/bin ``` in ``` interactive_cowsay_package ``` directory
2. Move ``` interactive_cowsay ``` file into ``` interactive_cowsay_package/usr/bin ```
3. ``` chmod 755 interactive_cowsay ``` - everyone can read and execute file
4. ``` mkdir DEBIAN ``` into ``` interactive_cowsay_package ``` directory
5. Create three text files inside ``` DEBIAN ```: ``` control, postinst, prerm ```
6. Install Package: ``` dpkg -b interactive_cowsay_package interactive-cowsay-1.0.deb ```