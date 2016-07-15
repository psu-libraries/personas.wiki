<img style="float: right;" width="300", height="300", src="https://upload.wikimedia.org/wikipedia/commons/0/07/Adrian_Pabst%2C_IEIS_conference_%C2%ABThe_Politics_of_Virtue%2C_the_crisis_of_liberalism_and_the_post-liberal_future%C2%BB.jpg">

**Job Title**: Fixed-term Research Faculty, College of Engineering Research Institute

**Location**: University Park

**Age**: 39

**Tag Line** Dust can kill.

***

### Profile
Rubie has a masters degree and extensive applied experience in his field. He has a young family and has recently relocated to the area to pursue professional opportunities for his wife. When a position at Penn State opened up that would allow him to continue to work in his field, he jumped at the opportunity. He has been in State College for 2 years and enjoys the benefits that raising a family in the area affords. 

### Job Description
Rubie was recently hired as fixed-term research faculty replacing the former assistant director of a research institute in the college of engineering that does more outreach and extension work with the state of PA than it does more traditional sponsored research. The institute has no tenure-line faculty, but does have a very capable set of fixed-term research faculty, many of whom are engineers. To date, the institute has primarily done statewide education on natural surface road management and maintenance through the state conservation districts. The institute produces a special rock aggregate to surface and repair natural surface roads that has anecdotally been very successful and is widely used to surface oil and gas drilling pads in the northern tier of the state. Rubie has been charged with developing a small empirical research program on the effects of implementing the institute's road aggregate and best management practices that they have been teaching for some time.


### Research
Rubie's initial research focus is on the production and fate of natural surface road dust as a potential surface water contaminant and air pollutant. He has successfully built a real-time dust monitor that can be mounted to a test vehicle and driven on natural surface roads to accurately quantify dust loads coming off of the roadway. His interest is now in quantifying environmental variables to explain the spatial variation in dust loads, including whether the roadway has been surfaced with the institute's special rock aggregate. Explanatory variables include time since last rain event, air temperature, vegetation canopy cover, insolation, and road surface temperature. Rubie is largely relying on ancillary datasets and collaborations to quantify the explanatory variables.

### Data
Rubie's dust monitor logs a reading into a .csv fie every 1s and they set the cruise control in their test vehicle as slowly as their vehicle's computer will allow, which is 25mph. They have a 1.5mi curvilinear road section in Rothrock State forest (not too far from the university) and another in Penn State's experimental forest that they're using to test and refine their field methods. They have a trimble GPS unit with rooftop mounted antennae that operates at some number of hertz refresh rate that usually logs a geographic position every second, but infrequently every 2s. Collaborators are collecting very high resolution (hundreds of returns per square meter), 3-dimensional lidar data on the vegetation canopy from below and vegetation tunnel including vegetation adjacent to the roadway. A vehicle mounted infrared temperature gauge is collecting road surface temperature every second into a .csv file. Daily rain events from the nearest weather station are downloaded into excel spreadsheets. An R-statistical package will calculate insolation with elevation models and canopy cover as input and output a raster file of equal spatial resolution as inputs that shows watts per meter squared for a daily time step.

### Technical skills
Most of Rubie's experience has been in the field collecting small datasets where the challenge has been getting to the field sites rather than wrangling and harmonizing large datasets. He has limited experience with low-grade GPS and GIS software, sufficient to do basic mapping of field site locations and singular observations at each site. He also has some experience with simple linear regression as a fairly brute-force analytical tool. He has no programming experience.

### Pain Points
Rubie has many pain points, most of which are related to spatially and temporally aligning his disparate datasets. His GPS receiver (and GPS in general) does not work well under dense forest canopy and he's finding that multiple passes on his test roadways are producing track-logs that are sometimes more than 15ft apart from one another (on a <15ft wide roadway) and even further from existing spatial road data layers. Furthermore, due to the temporally unevenly spaced GPS recordings, he isn't able to assign each dust reading a unique geographic location in a straight-forward way. 

The collaborators producing the lidar data are using the natural surface road study to develop a new set of methods and instrumentation for application in their own work (to be able to identify tree species and quantify timber volume using low-altitude remotely sensed data), and were willing to use the local state forest as a test site for a small contribution of money from the engineering institute. However, they require higher resolution GPS readings for the dust test roadway than Rubie can produce with his equipment in order to register their 3d data product to the earth's surface with comparable accuracy as the resolution of the data product that they will produce. The lidar team is struggling to process the volume of data (10s of millions of returns for the roadway section), that they are producing and even in a very simplified form, the data will be of a size and format that is unfamiliar and difficult to use for Rubie. Rubie has been meeting with the lidar team for some time now and even finding a common set of concepts and terms to communicate with each other has been a challenge.

Rubie will make multiple passes on his test roadways throughout days, weeks and the entire field season meaning that the volume of his temporal data (excluding the lidar data) is going to grow far beyond anything that he's tried to manage before. Lack of programming skills and familiarity with tools that will be able to manipulate all of these data is a pain point for Rubie.


