# Projects

##Avatar
![](https://farm1.staticflickr.com/418/31912484533_9cce91dfa8_z_d.jpg)
* Code: Saved locally as a .cs file.
* Issue: Can't load in current Squeak or Pharo because [B3D](#balloon-3d) is missing in both.
* Last Known Platform: Seems to work well in Squeak 3.6
* Loading: World -> Open -> File List; select cs and click "Install"
* Entry Point: `AvatarBuilder new openInWorld`

##Balloon 3D
* Fails to load in Squeak 5.1 - Error initializing VRML digit

#Platforms

* Squeak 3.6
  * Image: http://files.squeak.org/3.6/Squeak3.6-5429-full.zip
  * VM: Mac: Works with [4.0 VM](http://files.squeak.org/4.0/mac/Squeak%204.2.3beta1U.app.zip) (Included VM is Power PC only, and incidentally needs special software to unpack e.g. unarchiver via Mac App Store)