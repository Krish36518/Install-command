In this you will see step by step Procedure for installing and setting up CADENCE on your  RHEL 8.8 pc-

1.Make sure you have your license and hostname ready.

2.Install Cadence from the link below-(Request access, will open it in sometime)
https://drive.google.com/file/d/1TjjdglRMZiv-XTUaJbDwAqKHSvExdJvz/view?ts=69969daf

3.Make a directory "install" in - other locations - home - install

4.After cadence is downloaded succesfully, extract the files into this install folder by the command-
   gtar -xvzf Analog_RHEL(filename) -C /home/install

5.After this Change the cshrc file by command geddit cshrc in su mode. In file only the domain name must be changed.

6.Then change your hostname to the alloted one by the command in su mode-
hostnamectl set-hostname "enteryourhostnamehere"

7.Then channge the licsense key in the hosts file by command in su mode-
gedit /etc/hosts/
Here , after first line you need to put your hostname in format - systemname.hostname systemname
and at last add your url(eg.14.139.1..) and add c2s.cdacb.in after it

8.You have succesfully configured license now download remaining libraries , copy paste these 3 commands together is su mode first-

\# 1. Setup working mirrors and disable GPG checks
sudo rm -f /etc/yum.repos.d/rocky-*.repo
cat <<EOF | sudo tee /etc/yum.repos.d/rocky-working.repo
[baseos]
name=BaseOS
mirrorlist=https://mirrors.rockylinux.org/mirrorlist?arch=\$basearch&repo=BaseOS-8
gpgcheck=0
enabled=1
[appstream]
name=AppStream
mirrorlist=https://mirrors.rockylinux.org/mirrorlist?arch=\$basearch&repo=AppStream-8
gpgcheck=0
enabled=1
EOF

\# 2. Fix potential RPM database issues and clean cache
sudo rm -f /var/lib/rpm/__db*
sudo rpm --rebuilddb
sudo dnf clean all

\# 3. Update core libraries first to prevent 32-bit/64-bit conflicts
sudo dnf update -y libstdc++ glibc --nogpgcheck

9.Then run these 3 commands by copy pasting it directly-

sudo dnf install -y --nogpgcheck \
tcsh ksh redhat-lsb-core compat-openssl10 apr-util apr-util.i686 \
mesa-libGLU mesa-libGLU.i686 mesa-libGL.i686 \
libXp libXp.i686 libXrender.i686 libXext.i686 \
libXtst.i686 libXi.i686 libXft.i686 \
libXmu.i686 libXpm.i686 libXScrnSaver libXScrnSaver.i686 \
libnsl libnsl.i686 ncurses-compat-libs ncurses-compat-libs.i686 \
glibc-devel glibc-devel.i686 libstdc++.i686 elfutils-libelf-devel

\# 5. Fix the "libssl.so" error by creating symbolic links
sudo ln -sf /usr/lib64/libssl.so.10 /usr/lib64/libssl.so
sudo ln -sf /usr/lib64/libcrypto.so.10 /usr/lib64/libcrypto.so

\# 6. Refresh library cache
sudo ldconfig

10.Now up terminal in home/install and run theses commands (one by one) to open your cadence-
csh

source cshrc

virtuoso &

   
