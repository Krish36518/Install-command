# 1. Setup working mirrors and disable GPG checks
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

# 2. Fix potential RPM database issues and clean cache
sudo rm -f /var/lib/rpm/__db*
sudo rpm --rebuilddb
sudo dnf clean all

# 3. Update core libraries first to prevent 32-bit/64-bit conflicts
sudo dnf update -y libstdc++ glibc --nogpgcheck

# 4. Install all VLSI dependencies (Shells, 32-bit libs, and X11)
sudo dnf install -y --nogpgcheck \
tcsh ksh redhat-lsb-core compat-openssl10 apr-util apr-util.i686 \
mesa-libGLU mesa-libGLU.i686 mesa-libGL.i686 \
libXp libXp.i686 libXrender.i686 libXext.i686 \
libXtst.i686 libXi.i686 libXft.i686 \
libXmu.i686 libXpm.i686 libXScrnSaver libXScrnSaver.i686 \
libnsl libnsl.i686 ncurses-compat-libs ncurses-compat-libs.i686 \
glibc-devel glibc-devel.i686 libstdc++.i686 elfutils-libelf-devel \
libxcrypt-compat

# 5. Fix the "libssl.so" error by creating symbolic links
sudo ln -sf /usr/lib64/libssl.so.10 /usr/lib64/libssl.so
sudo ln -sf /usr/lib64/libcrypto.so.10 /usr/lib64/libcrypto.so

# 6. Refresh library cache
sudo ldconfig

















# Note: libxcrypt-compat has been removed per your request

sudo dnf install -y --nogpgcheck \
tcsh ksh redhat-lsb-core compat-openssl10 apr-util apr-util.i686 \
mesa-libGLU mesa-libGLU.i686 mesa-libGL.i686 \
libXp libXp.i686 libXrender.i686 libXext.i686 \
libXtst.i686 libXi.i686 libXft.i686 \
libXmu.i686 libXpm.i686 libXScrnSaver libXScrnSaver.i686 \
libnsl libnsl.i686 ncurses-compat-libs ncurses-compat-libs.i686 \
glibc-devel glibc-devel.i686 libstdc++.i686 elfutils-libelf-devel

# 5. Fix the "libssl.so" error by creating symbolic links
sudo ln -sf /usr/lib64/libssl.so.10 /usr/lib64/libssl.so
sudo ln -sf /usr/lib64/libcrypto.so.10 /usr/lib64/libcrypto.so

# 6. Refresh library cache
sudo ldconfig

