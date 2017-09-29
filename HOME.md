# HOW to make a OvOy Live Wallpaper

# About OvOy Live Wallpaper

OvOy Live Wallpaper brings fun, animated characters to your mobile desktop. Add flair to your plain background and life to your mobile interactivity! Choose your favorite game/anime character and let them make their home on your mobile desktop as an interactive friend today!

[Google Play](https://play.google.com/store/apps/details?id=mobi.ovoy.iwp)  
[Facebook](https://www.facebook.com/ovoylivewallpaper/)   
iOS (Coming Soon)   

# Setup and Prerequisites
1. Live2d/Spine anime Editor   
2. Download OvOy Live Wallpaper from [Google play](https://play.google.com/store/apps/details?id=mobi.ovoy.iwp) (version 0.853.* or above)  

# Prepare your project folder 
Project folder should contain below files. Please check [/ovoy_demo_project](https://github.com/ovoy/OvOyLiveWallpaper-howto/tree/master/ovoy_demo_project) . 

![image1](https://user-images.githubusercontent.com/2238547/28965261-c2af2230-7942-11e7-9a80-b3a2ae2b42d4.png)

### 1. Spine asset.
Export your spine asset as json format. Three files should be included in your export:   
xxx.atlas  
xxx.json   
xxx.png    

NOTE1: Please refer to [how-to-export-your-spine-asset](https://github.com/ovoy/OvOyLiveWallpaper-howto/wiki/User-Guide/_edit#how-to-export-your-spine-asset)  
NOTE2: Live2d (TBD)  
 

### 2. [My_Model_name].model.json  
Configure the properties in model.json  
```
{
    "type":"spine",
    "atlas":"owl_F_S.atlas",  // your spine atlas file
    "jason":"owl_F_S.json",   // your spine json file
    "skin":"default", // your spine skin
    "background":"background.png", //background image
    "locatearea":["50", "210", "900", "512"],  //define the area where your actor will be located
    "defaultRight":false, //if your actor facing right direction.
    "spine_height":"1157",  //refer to your spine json
    "spine_actor_screen_ratio":"0.2", //default actor size according to device screen height

    //define below animations for each OvOy Wallpaper state
    "IWP_STATE_HAPPY":["Wonder"],
    "IWP_STATE_TALKING":["Idle", "Hand-wave"],
    "IWP_STATE_IDLE":["Idle"],
    "IWP_STATE_WALKING":["L_Walk"],
    "IWP_STATE_WALKING2":["R_Walk"],
    "IWP_STATE_SAD_BORING":[],
    "IWP_STATE_EXCITING":[],
    "IWP_STATE_GOT_NOTIFY":["Hand-wave"],
    "IWP_STATE_RUNNING":["L_Fly"],
    "IWP_STATE_RUNNING2":["R_Fly"],
    "IWP_STATE_DIG":["L_Peck"],
    "IWP_STATE_DIG2":["R_Peck"],
    "CAMPAIGN_LIKE":["Hand-wave"],
    "CAMPAIGN_DISLIKE":["L_Peck"],
    "CAMPAIGN_COMMENT":["R_Walk"]
}

```

### 3. edit behavior.lua to custom your behavior of Actor.   
API: [/doc-api](https://github.com/ovoy/OvOyLiveWallpaper-howto/tree/master/doc-api)  
Sample: [/behavior](https://github.com/ovoy/OvOyLiveWallpaper-howto/tree/master/ovoy_demo_project/behavior.lua)  
### 4. provide the background image file which is defined in #2
### 5. provide dialog image


  
# Pack your project file and test
1. zip your project folder. ex:ovoy_demo_project.zip
2. push ovoy_demo_project.zip to your phone external storage.
ex:
```
adb push ovoy_demo_project.zip /sdcard/Download
```
3. Launch OvOy App and enter customs mode(自訂角色模式)  
![image2](https://user-images.githubusercontent.com/2238547/28967559-42ae6c60-794e-11e7-8245-b097c18ad6b4.png)


4. Select ovoy_demo_project.zip

5. Go back to desktop and test your model  
![image3](https://user-images.githubusercontent.com/2238547/28967592-6eb0b566-794e-11e7-92c5-7b6b55a92d6d.png)


# HOW-to export your spine asset
1. follow the user guide from esoteric software.   
http://zh.esotericsoftware.com/spine-texture-packer
2. use spine tool version 3.5 or above.  
3. disable Bleed.   
![settings_spine](https://user-images.githubusercontent.com/2238547/27312739-dd6b9cee-559c-11e7-8ac2-9ec194391a89.gif)
4. enable json  
5. export  


# HOW-to export your Live2d model
1. Support Live2d 2.0
2. Export two Live2d texture with 1024 size. ex: texture_00 and texture_01
3. It would be nice to mark boxes/hit area in your Live2d model, ex:  [body],[head],[chect],[leg].
4. Configure your Live2d canvas in 1080w x 1920h first before you design your model.
5. NOT support "screen" and "multiply" option in Drawing Mode.
(http://sites.cybernoids.jp/cubism2_en/modeler/drawable-object/about)
6. Place your ext and mtn in separate folder: /exp/,/mtn/

# HOW-to customize interactive behavior for your character(TBD)
OvOy wallpaper creator could edit the character's behavior in lua script.
You could find the sample in /ovoy_demo_project_live2d/behavior.lua

# Reference
[Live2d tutorial](http://www.live2d.com/usermanual/cubism2_cn/beginner-tutorial.html)