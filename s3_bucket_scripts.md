https://boto3.amazonaws.com/v1/documentation/api/latest/index.html

You need to save two files called 'credential' and config in .aws folder inside your home directory

# Check the connection
```aiignore
import boto3
from botocore.exceptions import BotoCoreError, ClientError

try:
    sts = boto3.client('sts')
    response = sts.get_caller_identity()
    print(response)
    print("Connected to AWS successfully.")
except (BotoCoreError, ClientError) as e:
    print("Failed to connect to AWS.")
    print(e)
```
# Check contents/folders in each buckets
```
import boto3
#Let's see the list of buckets first
for bucket in s3.buckets.all():
    print(bucket.name)
```
# Get body or data in each files of folders in bucket
```
import boto3

s3 = boto3.client('s3')
bucket_name = 'data-eng-resources'

# List objects in the 'python/' folder
response = s3.list_objects_v2(
    Bucket=bucket_name,
    Prefix='python/'
)

for obj in response.get('Contents', []):
    print(obj)
    key = obj['Key']
    print(key)
    print(f"--- Reading {key} ---")
    file_obj = s3.get_object(Bucket=bucket_name, Key=key)
    content = file_obj['Body'].read().decode('utf-8')  # decode to string
    print(content)
```
# Read body of a file in a folder from bucket and print/save it as dataframe/csv file
```
import boto3
import pandas as pd

s3 = boto3.client('s3')
bucket_name = 'data-eng-resources'
key = 'python/happiness-2019.csv'

# Get the object
obj = s3.get_object(Bucket=bucket_name, Key=key)

# Load into DataFrame
df = pd.read_csv(obj['Body'])  # obj['Body'] is a file-like object
print(df.head())
df.to_csv('happiness-2019.csv')
```
# Create a json data and save that into a specific folder a bucket
```
import boto3
import json

# Create S3 client
s3 = boto3.client('s3')

# Some info about me
data = {
    "name": "Xavier",
    "role": "Data Consultant",
    "Course": "Data-504",
    "skills": ["Python", "SQL", "MongoDB"],
}

# Convert dict to JSON string
json_data = json.dumps(data)

# Upload to S3
s3.put_object(
    Bucket='data-eng-resources',
    Key='xfrancis/xavier.json',
    Body=json_data,
    ContentType='application/json'
)

print("JSON file uploaded successfully!")
```
# Create a dataframe and save it as csv file into a specific folder of a bucket
```
import boto3
import pandas as pd
from io import StringIO

# Sample DataFrame
df = pd.DataFrame({
    'Name': ['Xavier', 'Kyle', 'Jesi', 'Noor'],
    'LastName': ['Francis', 'Godwin', 'Manza', 'Mughal' ]
})

# Convert DataFrame to CSV in memory
csv_buffer = StringIO()
df.to_csv(csv_buffer, index=False)

# Upload to S3
s3 = boto3.client('s3')
s3.put_object(
    Bucket='data-eng-resources',   # bucket name must exist
    Key='xfrancis/first_last_name.csv',   # S3 object key
    Body=csv_buffer.getvalue()
)

print("DataFrame uploaded successfully!")
```