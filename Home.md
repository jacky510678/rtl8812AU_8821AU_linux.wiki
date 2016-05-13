Welcome to the rtl8812AU_8821AU_linux wiki!

1.Make sure you have the required build packages

sudo apt-get install linux-headers-generic build-essential git



2.Download the updated source code



git clone https://github.com/abperiasamy/rtl8812AU_8821AU_linux.git



3.Compile the kernel module


cd rtl8812AU_8821AU_linux

make


3.Install it!


sudo make install

sudo modprobe 8812au