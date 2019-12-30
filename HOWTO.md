## How to use this module

### 1. Installation  
Install ProcessWire, then [Tasker](https://github.com/mtwebit/Tasker) and this module into site/modules.  
Enable Tasker, TaskerAdmin, DataSet and the appropriate DataSet import module.
They will create the necessary fields and templates. Review them and make changes if needed.  
Check the modules' config pages. See [Tasker's wiki](https://github.com/mtwebit/Tasker/wiki) and specify your task executor.

### 2. Testing
Enable debugging in Tasker.  
Create a new DataSet page and upload a CSV file to it.  
Add the following rule to the file's description field:
```json
{
  "name": "Testing the import",
  "input": {
    "type": "csv",
    "delimiter": ",",
    "header": 1,
    "limit": 10
  },
  "fieldmappings": {
    "title": 1
  },
  "pages": {
    "template": "basic-page",
    "selector": "title=@title"
  }
}
```
After saving the page an import link should appear below the file description. Click on the link to create an import task for the dataset. It will be executed by Tasker using the specified execution method.  
Check the task page for log messages.