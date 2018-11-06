### Added new Loading bar to show progress.


This loading bar will be displayed whenever a network request is pending. 
For certain requests the webpage will lock itself (Gray screen)
https://i.gyazo.com/fc0961d47d85534e7ebd96bf947ace84.mp4

***

### Added new button to connect with ICommands (~/.irods)


This button will connect using your ~/.irods setup.
![test](https://gyazo.com/6aeb441a3e5ddebe4f84bab6ec3da33a.png)


***

### Added ability to hide configuration menu.
https://gyazo.com/11be1da0f0c86903ab2399b625954e57

***

### Connection info will default to Cyverse Irods

If you have used previous versions you may need clear your cookies to see this change


***


### Updated overall theme

Now using simple Material Design CSS library.

*** 

### Others
1. Added notice to let user know when they aren't connected
2. Password will not be visible on all browsers
3. Fixed issue with home button not working
4. Updated how creating new files works

***
###

Requirements:
1. Uninstall all previous versions
2. pip install jupyterlab_irods==2.0.0
3. jupyter labextension install ijab@2.0.0
4. jupyter serverextension enable --py jupyterlab_irods
5. currently requires jupyterlab 35.3 if you need a lower version supported please open up an issue and i'll get to it as soon as possible
