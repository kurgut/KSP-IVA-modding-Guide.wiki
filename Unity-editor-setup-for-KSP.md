## 0. All downloads needed :

It is good rule of thumb to use [__7zip__](https://www.7-zip.fr/download.html) to extract any archives in general, instead of Winrar, or Windows built in archive extractor.
- Unity Hub : https://unity.com/download
- Unity 2019.4.18f1 : [Unity download archive](https://unity3d.com/get-unity/download/archive)
- PartTools_AssetBundles 2019.4.18f1 : https://forum.kerbalspaceprogram.com/topic/160487-official-parttools/
- ImageMagick : https://imagemagick.org/script/download.php

<br/>

## 1. Unity Hub
- download Unity Hub : https://unity.com/download
- Install it, open it, register and log in  

<br/>

## 2. Unity 2019.4.18f1 installation and project creation
- go to the [__Unity download archive__](https://unity3d.com/get-unity/download/archive), navigate to the **2019.4.18f1 version**, download it, and run the installer.  
- Note the installed location of Unity
- open Unity Hub, select **Installs** from left menu, then select **Locate**, then specify the installed location of Unity. Notice that the list should show “2019.4.18f1”
- Select **New Project**, then **3D Core**. **Name** your project and choose its **location**. Then select **Create Project**.
<img src="https://github.com/user-attachments/assets/cebaf90d-e99c-463c-b188-7d52fdefeccd" alt="Alt Text" width="712" height="400">  

<br/>
<br/>

## 3. Unity Configuration Part 1
- Download PartTools_AssetBundles 2019.4.18f1 from : https://forum.kerbalspaceprogram.com/topic/160487-official-parttools/, and extract the downloaded archive somewhere on your drive
- Select **Assets** > **Import Package** > **Custom Package** > Navigate to previously extracted archive and select it (PartTools_PackageForModders.unitypackage)
- A little window will pop up, make sure everything is checked (it should be already), then select Import
- On the bottom navigation window, go to **Assets** > **Plugins** > **KSPAssets**, Highlight KSPAssetCompiler.dll, then look at the right menu Inspector panel, and make sure that the **Validate References checkbox is Unchecked**. Do the same for the KSPAssets.dll (make sure that the checkbox is Unchecked)
![Screenshot 2024-12-23 152838](https://github.com/user-attachments/assets/0f422f01-e0b1-4bd7-8126-d0892e634143)
