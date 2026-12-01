## Current Windows installation

For new installations, follow the [Windows source-installation instructions in Medusa's README](https://github.com/pymedusa/Medusa#installation). They cover the current Python requirements, Git, a virtual environment, and starting Medusa.

### Legacy installer status

The latest published Windows installer is [v0.6, released June 26, 2019](https://github.com/pymedusa/MedusaInstaller/releases/tag/0.6), as checked on December 1, 2026. It predates Medusa's current Python requirements and is not recommended for new installations. Reports of the old installer hanging while installing Python have not been resolved by a new installer release; see [Medusa issue #9808](https://github.com/pymedusa/Medusa/issues/9808).

The historical walkthrough below describes that legacy installer. Use the current README instructions for a new setup. The source-installation quick start runs Medusa interactively and does not automatically create a Windows service.

## Existing Windows service installations

The installer uses a service (account) to run Medusa automatically on startup. This is a different account than your Windows user account which you use to login to Windows. Meaning that any network drive mappings are not existing for that (service) account and need to be created.
Or edit the service to run with another [account](https://technet.microsoft.com/en-us/library/cc755249.aspx) that has the network drive mappings setup.
Check the account and its access to your media directories in Windows Services.

If you are unable to get those setup correctly, you can always disable the service and start Medusa manually. Medusa will then run as the user that is logged in to Windows. Alternatively you can also install Medusa [manually](https://github.com/pymedusa/Medusa#installation).

---

## Historical installer walkthrough

The [2019 installer release](https://github.com/pymedusa/MedusaInstaller/releases/tag/0.6) is linked here for historical reference, not as the recommended installation method.
(Special thanks to VinceVal for compiling this installer.)  

Browse to the folder/location where you have placed the installer file and execute/run it.  

--
![1](https://cloud.githubusercontent.com/assets/7928052/9738295/15735238-564b-11e5-844e-74551c2e312a.png)  

You will be greeted by the welcome screen.
Click on `Next >` to processed with the installation.  

--

![2](https://cloud.githubusercontent.com/assets/7928052/9738296/1573a828-564b-11e5-9f2e-09a320ad02ee.png)

The next window lets you select the destination folder where you want Medusa to be installed. the default is `C:\Medusa`  
Use `Browse...` if you would like to change that location. Or enter the destination manually in the text-field.  
Click on `Next >` to to proceed with the installation.  

--

![3](https://cloud.githubusercontent.com/assets/7928052/9738298/1576b27a-564b-11e5-94a9-1df9408c0fe7.png)

The next window will ask if you would like a shortcut to be created in your start menu.  
If not than check the check-box `Don't create a Start Menu folder`  
Click on `Next >` to to proceed with the installation.  

--

![4](https://cloud.githubusercontent.com/assets/7928052/9738293/15725f7c-564b-11e5-997b-edf09e8f50bf.png)

The next window will let you set the port on witch Medusa will run. The default is `8081` and its advised not to change this, unless you have a good reason for it.  
Click on `Next >` to to proceed with the installation.  

--

![6](https://cloud.githubusercontent.com/assets/7928052/9738294/1572e820-564b-11e5-83d8-d5066919f89e.png)

The next window will ask if you would like to create a shortcut for Medusa on your desktop.  
For ease its recommended to create an shortcut on the desktop. But you can also decide to save the URL as a bookmark/favorite in your browser later.  
Click on `Next >` to to proceed with the installation.  

--

![7](https://cloud.githubusercontent.com/assets/7928052/9738297/15761806-564b-11e5-83b2-9061f3ddc0db.png)

The next window shows you an overview of the settings you have selected and the dependencies that will be installed together with Medusa.  
(Those dependencies are needed to run and update Medusa on your Windows machine.)  
Click on `Install` to to processed with the installation.  

--

![8](https://cloud.githubusercontent.com/assets/7928052/9738301/158b3088-564b-11e5-881d-029e5a13d73b.png)

The next window will start downloading the necessary files that are going to be used to install Medusa.  

--

![9](https://cloud.githubusercontent.com/assets/7928052/9738302/1590b3e6-564b-11e5-9c26-4eae91708094.png)

The next window will show you the installation of the downloaded files, this can take a moment depending on your machine.  

--

![10](https://cloud.githubusercontent.com/assets/7928052/9738299/158adaca-564b-11e5-8c6c-42e12a756d7b.png)

When the installing is complete you will get the `Finish` screen. Simply click on `Finish` to complete the installation.  
Congratulations, you have successfully installed Medusa.! :+1:

--

![11](https://cloud.githubusercontent.com/assets/7928052/9738300/158b1602-564b-11e5-979c-a1ee277d6a74.png)

Now you can access Medusa by opening your favorite browser and go to http://localhost:8081 to open Medusa's Web-interface.

--

---  

## Manual installation on Windows

Use the [current source-installation instructions](https://github.com/pymedusa/Medusa#installation), including the Windows PowerShell commands. Older SickRage installation guides describe dependencies and setup steps that may no longer apply to Medusa.
