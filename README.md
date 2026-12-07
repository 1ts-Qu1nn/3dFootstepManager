# 3dFootstepManager
A simple completely Designer friendly audio system for 3D Godot to help manage walking sound affects across multiple differing types of materials similar to that of Source games like Gmod and Half Life.

# What does it come with?
To start you off, the plugin comes with four stock audios from freesounds that are there simply as an example, I recommend replacing these with your own looping tracks.
It then comes with some scripts that you don’t need to touch at all (designer friendly!!!) as well as some assets you will need to play with to some capacity to get it to work.

# Setup
Adding to Your Project
Take the ‘3DFootstepManager’ file and drop it into the ‘addons’ folder of your Godot project. Make sure your project is closed as it will need to reload the project and can have issues if already open.






# In Engine Setup
Once added to the project, reopen it in the editor and head to your project settings > Globals.
From there click ‘Select Script/Scene’ and navigate to ‘addons > 3dFootstepManager > footstepPlugin > scripts’ and select ‘stepGlobal’. Without this, the plugin won’t work.
Next, open up your playable character Scene, navigate to 
‘addons > 3dFootstepManager > footstepPlugin > assets’ and 
drag the ‘footstepRaycast3D’ directly onto your CharacterBody3D
Finally, on any and every scene  where you will be using the
footstep system, in the same tab as the ‘footstepRaycast3D’,
drag and drop the ‘footstepManager’ scene anywhere, it doesn’t matter where.

Using the Plugin
The plugin works using case sensitive groups and .wav audio files. You must keep the audio file and group name the same. I.E : ‘genericFootstep.wav’ and ‘genericFootstep’
So, import your audio and set their names. Next head back to your project settings ‘Globals’ and add groups with the same name.
You will then need to give the ‘footstepManager’ the player character your game uses as well as any audio files in the ‘Audio Options’ array. There is no limit to how many audios you wish to use.
Finally, to set objects that you want to play certain sounds you will need to select them and add them to the group that matches the audio name.


