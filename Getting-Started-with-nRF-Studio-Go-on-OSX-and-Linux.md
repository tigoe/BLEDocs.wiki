1. Download and install [PlayOnMac](http://www.playonmac.com/en/)
2. Download [nRFGoStudio installer (32-bit) version 1.16.1](http://www.nordicsemi.com/chi/nordic/Products/nRFgo-Studio/nRFgo-Studio-Win32/22286).  Note that 1.17.0 crashed on OS X 10.9 as of 2014-06-09
3. Open PlayOnMac disk image
4. Drag PlayOnMac to Applications folder
5. Eject the PlayOnMac DMGr
6. Open PlayOnMac from /Applications

PlayOnMac will run you through a setup wizard. PlayonMac requires XQuartz and will download and install if necessary. 

7. Double click XQuartz.pkg to install.
8. XQuartz will install X11 if necessary. My machine installed XQuartz and then updated XQuartz, so there’s a lot of clicking Next or OK.  After installing XQuartz, I re-ran the PlayonMac installer and it installed the Microsoft fonts.

![Screenshot: PlayOnMac First Use](images/nRFGoStudioMac/playonmac-first-use.png)


![Screenshot: Please Download XQuartz for me](images/nRFGoStudioMac/please-download-xquartz-for-me.png)
![Screenshot: XQuartz Package](images/nRFGoStudioMac/xquartz-package.png)
![Screenshot: XQuartz Installer](images/nRFGoStudioMac/xquartz-installer.png)
![Screenshot: XQuartz Log out and Log in](images/nRFGoStudioMac/xquartz-log-out.png)
![Screenshot: New Version of X11](images/nRFGoStudioMac/x11-update.png)

![Screenshot: XQuartz installed](images/nRFGoStudioMac/xquartz-installed.png)

![Screenshot: Installing Microsoft Fonts](images/nRFGoStudioMac/microsoft-fonts.png)

![Screenshot: PlayOnMac Main Window. Click "Install a Program"](images/nRFGoStudioMac/install.png)

9. Select “Install a non-listed program”

a. ![Screenshot: Installing A Non-Listed Program](images/nRFGoStudioMac/install-non-listed.png)

b. ![Screenshot: You'll get an alert ...](images/nRFGoStudioMac/please-read-this.png)

c. The Manual Installation Wizard will open ![Screenshot: Manual Installation](images/nRFGoStudioMac/step1.png)

d. Select "Install a program in a new virtual drive" ![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/install-new-virtual-drive.png)

e. You can leave all the options unchecked and click Next. ![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/unselect-all.png)

f. Click the Browse button and browse to your nrf Go studio installer (likely named nrfgostudio_win-32_1.16.1_installer.msi) ![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/browse-and-select.png)

![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/selected.png)


g. Agree to the end user license agreement ![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/eula.png)


h. Select Typical
![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/select-typical.png)

i. Install
![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/step12.png)

j. Install the CDC driver ![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/install-cdc.png)

k. Agree to another EULA ![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/cdc-eula.png)

l. You can use the default install location ![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/cdc-location.png)

m. Finally, the install begins ![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/cdc-installs.png)

n. Choose the program in PlayOnMac that you want to create a shortcut for. This will show up on your Desktop ![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/make-shortcut.png)


o. Name the shortcut ![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/make-shortcut-name.png)


10. From the File menu, choose New -> nRF8001

11. Click nRFGoStudio ![Screenshot: PlayOnMac Wizard ](images/nRFGoStudioMac/click-nrfgostudio.png)

