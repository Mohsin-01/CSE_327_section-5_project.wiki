

User Case Name: insert accident record
Actor: 1. Police
	2. Admin
Scenario:
1.	Input collided vehicle number, passenger number in vehicle
2.	Collided vehicle number should not more than 2, passenger number not more than 6
3.	 Input of accident #, accidental vehicle #,wounded number of driver, wounded number of passenger, date of accident, reporting time and date
4.	Type of accident
5.	Weather on accident day
6.	Traffic control system
7.	Type of road
8.	Check vehicle is registered or not
9.	Police can only entry the data and view some specific info
10.	Admin have the authority to edit and view all info
11.	Storage of user account into database
Exception:
1.	Required page not found
2.	No database connection
3.	Duplication of data
4.	Password less than 8 character length
5.	police access to edit information
Pre-condition:
1.	Log in successfully
2.	Check weather  collided vehicle numbers are not more than 2 and passengers number are 6
Post-condition:
1.	Successful –user Details matched, collided vehicles number are 2 , passengers in vehicle  are 6
2.	Unsuccessful – Failure Message 
3.	Exception – Stay in same page, unique accident id, police can only view info and entry data, password length should be 8 character



User Case Name: insert accident record -2 
Actor: 1. admin
Scenario:
1.	Input collided vehicle number, passenger number in vehicle
2.	If collided vehicle number more than 2 and passenger number more than 6
3.	 Input of accident #, accidental vehicle #,wounded number of driver, wounded number of passenger, date of accident, reporting time and date
4.	Type of accident
5.	Weather on accident day
6.	Traffic control system
7.	Type of road
8.	Check vehicle is registered or not
9.	Admin have the authority to edit and view all info
10.	Storage of user account into database
Exception:
1.	Required page not found
2.	No database connection
3.	Duplication of data
4.	Password less than 8 character length
Pre-condition:
1.	Log in successfully
2.	Admin log in
3.	Check weather  collided vehicle numbers are more than 2 and passengers number are more than 6
Post-condition:
1.	Successful –user Details matched, collided vehicles number are 2 , passengers in vehicle  are 6
2.	Unsuccessful – Failure Message 
3.	Exception – Stay in same page, unique accident id, password length should be 8 character





User Case Name: Drive
Actor: 1. Police
	2. Admin
Scenario:
1.	 Input of driver - 1 id, driver -1 name , driver - 1 license, expired date of driver-1 license, gender of driver -1 ,  driver -1 age, condition of driver -1, ware seat belt or not?
2.	 Input of driver - 2 id, driver -2 name , driver - 2 license, expired date of driver-2 license, gender of driver -2,  driver -2 age, condition of driver -2, ware seat belt or not? 
3.	View driver-1 accident #,date of accident, accident type, and accidental location,  
4.	Police can only entry the data and view some specific info
5.	Admin have the authority to edit and view all info
6.	Storage of user account into database
Exception:
1.	Required page not found
2.	No database connection
3.	Duplication of data
4.	Accident and location function fill up first
5.	police have not access to edit information
Post-condition:
1.	Successful –user Details matched
2.	Unsuccessful – Failure Message 
3.	Exception – Stay in same page, admin can access to edit info, vehicle related data need to show for make sure so that correct data input for the correct vehicle. 




User Case Name: Vehicle
Actor: 1. Police
	2. Admin
Scenario:
1.	Insert accident id
2.	 Input of vehicle -1 id, vehicle -1 owner name , address of vehicle -1 owner,  type of vehicle -1 (bus, truck, car etc) , speed type of vehicle -1 
3.	 Input of vehicle -2 id, vehicle -2 owner name , address of vehicle -2 owner,  type of vehicle -2 (bus, truck, car etc) , speed type of vehicle -1 
4.	View  accident id ,date of accident, accident type, driver id, driver name and accidental location
5.	Police can only entry the data and view some specific info
6.	Admin have the authority to edit and view all info
7.	Storage of user account into database
Exception:
1.	Required page not found
2.	No database connection
3.	Duplication of data
4.	Accident ,driver and location function fill up first
5.	police have not access to edit information
Post-condition:
1.	Successful –user Details matched
2.	Unsuccessful – Failure Message 
3.	Exception – Stay in same page, admin can access to edit info, vehicle related data need to show for make sure so that correct data input for the correct vehicle. 



Use Case Name :  Searching for Details
Actor                  :  1.Police
                                        2. Admin
Scenario            :  
                             1. Input user ID and password.
                                       2. Check user ID and password (user authentication).
                                       3. Save ID and password.
                                       4. Remember password.
Exception          : 
                             1. Required page not found.
                                      2. No database connection.
Pre condition     : URL of ‘DETAIL’ hyperlink page
Post condition   : 
                             1.  Successful- Details found.
                                      2. Search new details.
                                      3. Unsuccessful- Details not found

User Case Name- finding location
Actor –
1.	Police
2.	Admin
Scenario – 
1.	Check for network connection
2.	Check accident happen in connected road or not(yes or not)
3.	Input name of nearest Thana of accidental location
4.	Distance from Thana
5.	Reason of accident
6.	Maintain traffic rules or not
7.	Road - 1 name and distance of location from nearest thana
8.	Road – 2 name and distance of location nearest thana
9.	Name of  connecting location and distance from nearest thana

Exception-
1.	No database connection
2.	Required page not found
3.	Accident  should happen in connected way  road
4.	Duplication of data
Pre-condition:
1.	Log in successfully
2.	Determine Accident type and accident id 
3.	Check weather  collision happen in connected road
Post-condition –
1.	Successful – accident details matched 
2.	Unsuccessful – show failure message
3.	Exception – database connected successfully, stay in page, accident happen in connected 

User Case Name- finding Location
Actor –
1.	Police
2.	Admin
Scenario – 
1.	Check for network connection
2.	Check accident happen in connected road or not(yes or not)
3.	Input name of nearest Thana of accidental location
4.	Distance from Thana
5.	Name of road

Exception-
1.	No database connection
2.	Required page not found
3.	Accident  should happen in connected way  road
4.	Duplication of data
Pre-condition:
1.	Log in successfully
2.	Determine Accident type and accident id 
3.	Check weather  collision happen in one way road
Post-condition –
1.	Successful – accident details matched 
2.	Unsuccessful – show failure message
3.	Exception – database connected successfully, stay in page, accident happen in one way 


