# Documentation - Couple Interaction Detector

`What is this project about? We records videos of people at group meeting and monitor the people who they were interacting`

`Why is it important to solve? There are many group meetings that need to detect who the strong or the weak is`

*BE AWARE - use a compatible python version that appear in the repository*

**BE CAREFUL - Download one more directory named 'models' and put it into 'OpenPose_demo_1.0.1' directory:**

[Download 'models'](https://drive.google.com/file/d/17Ok4SfOXYMbD2lg86jIuHeoUVlLfnvQp/view?usp=sharing)

## How To Config Locally?
     Define new environment variables:
        1. Open 'cmd' program
        2. Execute the command: 'py full_path/OpenPose_demo_1.0.1/Global_Var_Installer.py' or 'python full_path/OpenPose_demo_1.0.1/Global_Var_Installer.py'
        3. Write 'set' and than enter to verify that the environment variables were defined well
        If the environment variables did not define well, do the next steps:
            1. Open 'cmd' program
            2. Copy the full path of 'OpenPose_demo_1.0.1' directory
            3. Write the command: 'SETX CUSTOM_OPEN_POSE=' and append this the full path you copied
            4. Copy the full path of 'OpenPose_demo_1.0.1/images_buffer' directory
            5. Write the command: 'SETX IMAGES_BUFFER=' and append this the full path you copied
            6. Copy the full path of 'OpenPose_demo_1.0.1/output_values' directory
            7. Write the command: 'SETX OUTPUT_VALUES=' and append this the full path you copied	
            8. Write 'set' and than enter to verify that the environment variables were defined well				
## How To Take The Calibration Images?
    1. Connect 4 cameras with usb to your computer [logitech c920 is recommanded]
    2. Open 'cmd' program
    3. Execute the command: 'py full_path/CamCircEnv.py' or 'python full_path/CamCircEnv.py'
        * Determine a number to each person as prework
    4. Press 'i' - to take the calibration images	 
    5. Say to person x to look at person y and press 'y' key to take that image
        * Repeat this method where y equals to each group member
    6. Say person x to look straight and press '5' key to take that image
        * At the end of each image taking, you will see a preview of that image to decide if it is good enough, if it doesn't take immidiately another one - the last one will stay!
    7. Press 'Esc' to finish the process of current person x
    8. Repeat This process for each participate in the group [total images amount is 4*4 at the end] 
    - IMPORTANT: Take all calibrated images into 'buffer_images' directory
## How To Compute Calibration Key-points?
    - You can do this step using another directory than 'buffer_images' and the output will be stored still in 'output_values'
    1. Open 'cmd' program
    2. Execute the command: 'py full_path_to/PoseDetector.py [optional->custom image directory relative name into OpenPose directory] or 'python full_path/PoseDetector.py [optional->custom image directory relative name into OpenPose directory]
    - IMPORTANT: No parameters will cause to use 'IMAGES_BUFFER' environment variable which was defined earlier
    - The process will apply on each image into 'buffer_images' directory and store outputs into 'output_values' directory
## How To Execute The Application?
    1. Open 'cmd' program
    2. Execute the command: 'py full_path_to_CamCircEnv/CamCircEnv.py' or 'python full_path_to_CamCircEnv/CamCircEnv.py'
    3. Press 'o' - show matches
### Example 1 - No Interaction:
![No_Interaction](https://github.com/itaycsguy/3D_Cameras/blob/master/Demo_Frames/Capture4.PNG)
### Example 2 - One Interaction:
![One_Interaction](https://github.com/itaycsguy/3D_Cameras/blob/master/Demo_Frames/Capture1.PNG)
### Example 3 - One Interaction:
![One_Interaction](https://github.com/itaycsguy/3D_Cameras/blob/master/Demo_Frames/Capture2.PNG)
### Example 4 - One Interaction:
![One_Interaction](https://github.com/itaycsguy/3D_Cameras/blob/master/Demo_Frames/Capture3.PNG)
### Example 5 - One Interaction:
![One_Interaction](https://github.com/itaycsguy/3D_Cameras/blob/master/Demo_Frames/Capture6.PNG)
### Example 6 - Two Interactions:
![Two_Interactions](https://github.com/itaycsguy/3D_Cameras/blob/master/Demo_Frames/Capture5.PNG)

Thanks and have fun!