### Introduction to Navcam images

For autonomous driving on Mars every rover is equipped with a set of (Left and Right) Navigation camera's. From the photo's made with these Navcam's a depth map is computed which is used by the rover to avoid collisions with rocks or other obstacles. These depth maps, which are basically digitized Martian landscapes, get transmitted back to earth with all other obtained data and after a four month period they appear online in the Planetary Data System Imaging archive from NASA.
 
The Navcam-importer addon is able to locate and decode these depth maps and import them into Blender. The only thing required is the filename of a valid Left Navcam image to retrieve the corresponding image and depth data from the NASA/PDS archive. Example filenames are:  
- for Spirit:        2N227484705MRDAS2JP1981L0M1  
- for Opportunity:   1N142657823MRD3221P1971L0M1
- for Curiosity:     NLB_499684210EDR_F0501222NCAM00290M_

### Obtain Navcam image filenames

To find Navcam image filenames there is the excellent mac/ios application Midnight Planets written by Mike Howard. This app can be downloaded from the [App Store](https://itunes.apple.com/us/app/midnight-planets/id556475069?ls=1&mt=12) and allows you to follow the rovers Spirit, Opportunity and Curiosity almost in realtime.

Alternatively, Navcam filenames can be found on these websites:  
http://www.midnightplanets.com/  (for all three rovers)  
http://www.curiositymsl.com/ (for Curiosity only)  

Note that the Midnight Planets app as well as mentioned websites show the most recent received images first. These images will not work because the addon requires the depth maps which become available four months after image retrieval. At time of writing, the addon will work with Navcam photo's taken in the following time ranges, measured in Martian days (Sols). 
- Curiosity, from sol 1 to sol 1159.
- Opportunity, from sol 1 to sol 4140.
- Spirit, from sol 1 to sol 2186. 

To keep updated about the PDS release schedule check the following links:  
http://pds-geosciences.wustl.edu/missions/msl/  
http://pds-geosciences.wustl.edu/missions/mer/  

### Get Navcam filenames from the Midnight Planets app

Start the Midnight Planets app. Initially it will show images from multiple camera's. To show only Navcam images follow the steps in this image.

![mp_selectnavcam](http://i.imgur.com/QuA052m.jpg)

To obtain the Left Navcam image filename for Curiosity, follow the steps on the next image. Select all 36 characters of the name, including the trailing underscore, and copy it.
For Spirit and Opportunity the filenames are 27 characters long.

![mp_getnavcamimagename](http://i.imgur.com/ZknGd3y.jpg)

### Get Navcam filenames from the Midnight Planets website

Open www.midnightplanets.com in a browser. Select an appropriate rover/sol combination and check the thumbnail tooltips on the page for left Navcam images. Click the thumbnail and the following page will display the image filename. Copy it.

![mp-web-page-both](http://i.imgur.com/505OOMe.jpg)

### Using the Blender Navcam-importer addon

Startup Blender with the Navcam-importer addon installed and paste the copied filename into the popup menu of the addon.

![mpbl_navcamname_import](http://i.imgur.com/m7yQJE8.jpg)

Press OK and be patient, the addon will now download the corresponding image and depth map and stitch the data together into a UV textured mesh. The process takes about a minute to complete. Blender will be unresponsive but the progress of the addon can be followed in the terminal window. When the addon is finished Blender can  render the scene immediately.

![mpbl_import_render_result](http://i.imgur.com/ymcIuSH.jpg)

