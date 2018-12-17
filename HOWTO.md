## How to use this module

### 1. Create a field that contains data set files (e.g. dataset_files)
Enable the description field for files that contains the import rules for files.  
(See the Wiki:import rules for more details.)

### 2. Create a global description field for data sets (e.g. dataset_description).
This is necessary as files are optional, data sets may specify external resources to import data from.

### 3. Create a template for storing data sets (e.g. DataSet) that contains the following fields
- dataset_description  
- dataset_files (+ description) (individual sources with description)

### 4. Install and configure the module
Specify the DataSet template and fields described above.