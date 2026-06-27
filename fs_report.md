-e This file is a merged representation of the entire codebase, combined into a single document

## Purpose
This file contains a packed representation of the entire repository's contents.
It is designed to be easily consumable by AI systems for analysis, code review,
or other automated processes.

## File Format
The content is organized as follows:
1. This summary section
2. Repository information
3. Directory structure
4. Multiple file entries, each consisting of:
  a. A header with the file path (## File: path/to/file)
  b. The full contents of the file in a code block or first three lines for files with .csv extensions

## Usage Guidelines
- This file should be treated as read-only. Any changes should be made to the
  original repository files, not this packed version.
- When processing this file, use the file path to distinguish
  between different files in the repository.
- Be aware that this file may contain sensitive information. Handle it with
  the same level of security as you would the original repository.

## Notes
- This file includes only .ipynb and .csv file contents in full or partial form
- All other file types are represented only through the directory structure
- Binary files are not included in this packed representation. Please refer to the Repository Structure section for a complete list of file paths, including binary files

# Directory Structure

````
./
fs_report.md
.gitkeep
notebook.ipynb
USvideos.csv
````
-e 
# Files
-e 
## File: USvideos.csv
````
video_id,trending_date,title,channel_title,category_id,publish_time,tags,views,likes,dislikes,comment_count,thumbnail_link,comments_disabled,ratings_disabled,video_error_or_removed,description
zNqCVTs38nU,17.14.11,Heidelberg's nifty hook-and-lateral to the left tackle,D3sports.com,17.0,2017-11-13T02:15:30.000Z,"D3sports|""NCAA Division III""|""D3sports.com""|""D3football.com""|""Division III football""|""#d3fb""|""college football""|""Division III (Sports Association)""",4569.0,35.0,18.0,19.0,https://i.ytimg.com/vi/zNqCVTs38nU/default.jpg,False,False,False,"Tyler Stoyle hits Demetrius Magee for a short gain, who then laterals it to the left tackle, Brock Riggs, who comes around to score the touchdown for Heidelberg. It put the Student Princes up 49-20 on Capital in a Division III football game on Nov. 11, 2017."
xfmipNU4Odc,17.14.11,Edna's registered owner thought she was dead for 2 years!!!,Hope For Paws - Official Rescue Channel,15.0,2017-11-10T18:02:04.000Z,[none],284666.0,16396.0,81.0,949.0,https://i.ytimg.com/vi/xfmipNU4Odc/default.jpg,False,False,False,Please donate $5 and help us save more lives:\nhttp://www.HopeForPaws.org\nThank you Doggies 911 for finding her an amazing home  :-)\nhttp://www.doggies911rescue.org
````
-e 
## File: notebook.ipynb
````
{"nbformat":4,"nbformat_minor":5,"metadata":{"kernelspec":{"display_name":"Python 3 (ipykernel)","language":"python","name":"python3"},"language_info":{"name":"python","version":"3.8.10","mimetype":"text/x-python","codemirror_mode":{"name":"ipython","version":3},"pygments_lexer":"ipython3","nbconvert_exporter":"python","file_extension":".py"}},"cells":[{"source":"## Data Inspection & Cleaning","metadata":{},"id":"ae8c2bc8-4075-41ea-ac9c-98551cc402bb","cell_type":"markdown"},{"source":"import pandas as pd\n\n# Load the dataset\nfilename = \"USvideos.csv\"\ndf = pd.read_csv(filename, encoding=\"latin-1\")\n\n# Check for missing values (optional, for inspection)\nmissing_values = df.isnull().sum()\n\n# Convert engagement columns to numeric\nfor col in [\"views\", \"likes\", \"dislikes\", \"comment_count\"]:\n    df[col] = pd.to_numeric(df[col], errors=\"coerce\")\n\n# Parse publish_time as datetime\nif \"publish_time\" in df.columns:\n    df[\"publish_time\"] = pd.to_datetime(df[\"publish_time\"], errors=\"coerce\")\n\n# Output cleaned DataFrame\ncleaned_df = df","metadata":{},"id":"3fea6c22-60d5-46ae-931f-e00252286cfc","cell_type":"code","execution_count":1,"outputs":[]},{"source":"## Exploratory Data Analysis — Engagement Metrics","metadata":{},"id":"aae29c1e-c573-47ce-8440-cfc6b40a58bf","cell_type":"markdown"},{"source":"import matplotlib.pyplot as plt\n\n# Plot the distribution of views\n","metadata":{},"id":"c81563ce-f8e0-4092-938d-c29977abb1bc","cell_type":"code","execution_count":1,"outputs":[]}]}````
