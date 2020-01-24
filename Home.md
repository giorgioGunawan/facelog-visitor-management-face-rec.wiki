Welcome to the facelog-visitor-management-face-rec wiki!

The maintainers and developers of this repo is:
* Giorgio Gunawan (grggnwn@gmail.com)
* Vincent Ng (ngkauiin@gmail.com)

The system can be described in 2 parts that is:
1. The website that runs on:
   - HTML & CSS
   - Javascript
   - PHP
   - Google Sheets (As Database)

2. Facial recognition and flagger software running on:
   - Robot Operating System - C++
   - Python 
   - Google Sheets (As Database)

To be able to operate the system, part 2 requires Linux (at least Trusty).
A working example is shown here: https://www.youtube.com/watch?v=kLG9VKfHryc&t=5s

How to set up and use another_ws
1. Have Ubuntu (trusty or higher), ROS (indigo or higher) installed
2. Git clone this source code
3. Open up terminal and source it by "source devel/setup.bash"
4. Perform the following commands:
*      i. Tab 1 "roscore"
*      ii. Tab 2 "rosrun usb_cam usb_cam_node usb_cam_node/image_raw:=camera/image_raw _image_height:=480 _image_width:=640"
*      iii. Tab 3 "rosrun face_recognition Fserver"
*      iv. Tab 4 "rosrun face_recognition Fclient"
*      v. Tab 5 (cd src/beginner_tutorials/script) "python flagger.py"
5. Reset 4.iii, 4.iv, 4.v everytime you update a person, either new or existing


How to set up and use visitorlog.dx.am folder

The folder visitorlog.dx.am is currently hosted on AWARDSPACE that is a free hosting website. It contains code that parses, scrapes and manipulates the google sheet database. It is ALREADY hosted and does not need to be touched. IF to be replicated, do change the google sheets ID and make your own. The current databases are: 
* Visitor Database - to log in informations about visitors and keep it 
* Flags - as a flag that can be manipulated from buttons on the website and will signal ROS codes to turn on (e.g camera) 
* Contact Email - to add emails of employees so visitors can contact them when they come over using automated email