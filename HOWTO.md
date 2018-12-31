## How to use this module

### 1. Create a field that contains data set files (e.g. dataset_files)
Enable the description field for files that contains the import rules for files.  
(See Wiki:import rules for more details.)

### 2. Create a global description field (e.g. dataset_description).
This field describes what templates are used by the data set. (Used to purge data.)

### 3. Create a template for storing data sets (e.g. DataSet)
It should contain the following fields
- dataset_description  
- dataset_files (+ description) (individual sources with description)

### 4. Install and configure the module
Specify the DataSet template and fields described above.  
Also install and set up the module's dependencies (Tasker and TaskerAdmin).

### Test the import
Create a template (e.g. Data) that stores test data.
Create a dataset and upload a large CSV file to it.  
Add the following rule to the file's description field:
```yaml
name: Testing the import
input: # Source configuration
  type: csv
  delimiter: ','
  header: 1
  limit: 10  # uncomment this if the first import was successful
fieldmappings: # specified as field_name: csv_column_id (1, 2, 3, ...)
  title: 1
pages:  # Config for child pages
  template: Data
  selector: 'title=@title'
```
After saving the DataSet page an import button should appear below the file description.  
Start the import.  
This creates a task that will be executed by Tasker. You can monitor its execution and check its logs for errors.
