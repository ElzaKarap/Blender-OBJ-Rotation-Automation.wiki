### Running the script in Blender

- Run blender from the terminal
> Script is not finished: major things that are missing (1) background not set (2) lights not set (3) does not render by rotation fragments (4) not generates .gif rotation animation (5) code revision is needed (this is my first Pythin code). Below this section is the manual step-by-step guide on .gif animation creation from OBJ file with the help of blender and third-party online tool to generate .gif.

`cd C:\Program Files\Blender Foundation\Blender`

`blender.exe`

https://www.useloom.com/share/90ec4c13089c464284c6574b9982ad60

***

### Manual guide
 
- Delete the default square
     - Right click to select (orange outline appears)
     - < X > to delete

https://www.useloom.com/share/6c43e0b33ec443fd8b38064cc1932afe

- Import OBJ: 
    - File -> Import -> Wavefront (.obj)
    - Choose the .obj file
    - When loaded press and hold "G" key to move the object
 
https://www.useloom.com/share/b6d2699076c841f0a782fabd33ad3369

- hold "g" key to move the object
- hold "s" to scale the object
- use mouse's scrolling wheel to resize and reposition the scene

- Set origin to geometry

https://www.useloom.com/share/226af0eaa179491ca4918ee2067b953b

- Point the camera to the object
    - View -> Align View -> Align Active Camera
    - Scale to keep margins between object edges and the scene borders
    - Select View -> Camera to see how the object will be rendered
    - on the right menu (press "n" to see) select "Lock camera to view" checkbox

https://www.useloom.com/share/0ab03c52122f461b80ef79bfa0db7eb0

- Add a background image
> background tutorial: https://www.youtube.com/watch?v=ABxXePrWZjM

    - Press "n" key to pen the right panel
    - scroll down to find the background image 
    - check the box -> choose background
    - scroll down to set an opacity to 50% (or so)
    - press F12 to see how the object will be rendered
    - select Editor view icon (next to View selector) to "3D View" to change back to an editor mode

![background](https://github.com/ElzaKarap/Blender-OBJ-Rotation-Automation/blob/master/background.png)
   
- Render borders
> Render border tutorial:  https://www.youtube.com/watch?v=94UsZw6mTaE

- Generate the rotation clip on timeline
    - click to timeline and press "s" at 0 frame to indicate the start frame
    - click to the scene and press "i" key, select "rotation" from the list, to keyframe starting position
    - click to timeline and press "e" at 40 frame to indicate the end frame
    - change the Z axis to 355 degrees, press enter
    - click to the scene and press "i" key, select "rotation" from the list, to keyframe the end position
    - For smooth linear rotation go to “Graph Editor” view -> Key -> Interpolation mode -> Linear 

https://www.useloom.com/share/b0b3a05281aa476b9cd61f2c25532220

- Set 3 point light 
> Probably there is an easier way to light the scene in Python

- Add cameras to lighten the scene ( e.g. three-point lighting principal, or something simplier)
    - 45 degree to the camera (key light), 90 degrees from the key light (secondary), third one behind
    - Size to ~40

https://www.useloom.com/share/f8018485a77c4413bd6d6469b753824b

- Set background

https://www.useloom.com/share/e2378b3759994e83b7ba57982c0c4f3b

- To export go back to properties -> assign a png -> assign a folder to export -> assign a resolution click Animation

https://www.useloom.com/share/4a427d7e754a4166ae02e21e5f8040d3

- Render the animation with the background
> source: https://www.youtube.com/watch?v=a7DTNLmqbHA

https://www.useloom.com/share/e2378b3759994e83b7ba57982c0c4f3b

- import rendered .png files to http://gifmaker.me/

> for automation probably need to use ffmpeg: https://gist.github.com/gka/148bbad67871fa6ca8d0b97e4eee94b5

https://www.useloom.com/share/14010150e86a45a69f40c19feb0b8770