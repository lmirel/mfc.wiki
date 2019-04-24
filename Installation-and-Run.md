# on Rapsbian/DietPI
- you need libusb-1.0 and libudev: apt install libusb-1.0-0-dev libudev-dev

go into your client dir (e.g. 'clients/pcars') and run: make<br>
start the client with: sudo ./mfc-cli-pcars2<br>
go into mfcserver and run: make<br>
start the server with: sudo ./mfc-main-svr<br>

if you're using the USB extractor and mfcxtractor tools, you need to build and start those too.<br>
build the usbxtractor tool with 'make' in usbxtractor/sw<br>
build the mfcxtractor tool with 'make' in mfcxtractor<br>
start each of them with sudo into their respective directories. later on, the web app may be used for this or you might want to start them all automatically using the systemd or rc.local/profile (in /etc) function.