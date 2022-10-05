## DataSet export
It is possible to export data from PW pages in CSV format.  
The module provides a CSV renderer that can be used in your template, e.g.:  
```
  header("Content-type: text/csv");
  echo wire('modules')->DataSetRenderer->renderCSV($page);
  exit();
```

### Export rules

The "global config" section of the dataset page may specify export rules in the following form:
```
pages:
  template: Template_name_of_data_pages
export:
  fields: [ field_name1, field_name2, ...  ]
  delimiter: ';'
  header: 1
```

If the field is a page reference you can specify what field of the referenced page will be printed using this format:
`page_ref_field: field_name`

### Example:
```pages:
  template: Event_Marriage
export:
  fields: [ marriage_id, husband_ref_by_id: person_id, wife_ref_by_id: person_id, place_ref_by_id: title, datetime, datetime_accuracy, source_text ]
  delimiter: ';'
  header: 1```