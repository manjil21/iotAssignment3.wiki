# Description of codes: 
## Arduino 
* *location1.ino - runs on location one where there is temp sensor , light sensor and RGB LED light
* *location2.ino - runs on location two where there is temp sensor , light sensor and fan motor
* *location3.ino - runs on location one where there is temp sensor and light sensor

## RasPieVM
* *location1withlight.py - runs on VM of and sends data from location 1 to the cloud and controls led light 
* *location2withlight.py - runs on VM of and sends data from location 2 to the cloud and controls fan 
* *location3withlight.py - runs on VM of and sends data from location 3 to the cloud 
* * write_to_csv.py -    extracts data from cloud database and writes it to a csv file
* * data_visualization.py - performs data analysis and data visualization 

## Cloud
* * lambda_checkdata.py - code of the lambda function which checks the last data added to the database and return message
* * lambda_writetodb.py - code of the lambda function which receives data from API call and writes it to the database




