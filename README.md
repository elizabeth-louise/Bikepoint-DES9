# TFL Bikepoint API

This pipeline extracts from the [TFL Bikepoint API](https://api-portal.tfl.gov.uk/api-details#api=BikePoint&operation=BikePoint_GetAll). This pipeline was built alongside coach Jenny when learning the fundamentals of data engineering.

### What do you need to use this?

To use this pipeline you will need Python 3.8+, an AWS account (Access Key and Secret Key), and an AWS S3 bucket with object write access. Store the keys inside a .env file.

Install any extra python packages via the requirements.txt.

# The Process

We followed at ELT pipeline and created a loose use case for the data. This was that we wanted to see what locations have the most bikes/bikepoints at certain times to help when planning a trip across London.

## Extract

We developed an extract.py script which extracts the data from the API and stores the outputted .json file into the data folder (created within the code) named with the extract datetime. It also returns any error codes if any issues occur and logs the progress of the script.

## Load

We then created a load.py script - this loads the .json files into the AWS S3 bucket.

After writing all the python, we then modularised the code. This meant creating functions out of the two .py scripts and forming a main.py script that compiles every step into one script. This makes it easier when orchestrating as we only need to run one file. We scheduled the file to run every 15 minutes as we wanted up to date data for our use case. 

We then loaded the data into Snowflake using storage integration and an external stage. We automated this process using Snowflake's Snowpipe. 

## Transform

We unnested and flattened the .json files and modelled the data into 3 tables: a fact, dimension, and location table. By normalising the data, this makes it easier to apply it to multiple different use cases and aggregate up to different levels. 

<img src= 'assets/SQL transformations sketch.png'>

We automated the SQL transformations in Snowflake with procedures and tasks. We also used streams to ensure only new data was being added to specific tables and allow for historic records of type 2 slowly changing dimensions. See the sketch below:

 <img src='assets/Snowflake automation sketch.png'>