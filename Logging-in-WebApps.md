This page borrows information from the corresponding wiki page in the chaise repo. Click [here](https://github.com/informatics-isi-edu/chaise/wiki/Logging) for more details.

## Attributes
Following are the default attributes that you can find on all the requests:

- `cid`: The app name (record, recordset, recordedit).
- `wid`: The window id (randomly generated).
- `pid`: The page id (randomly generated).
- `schema_table`: The `schema:table` combination.
- `action`: A pre-defined string that implies what the request was for. Refer the action list below for more information.

Following are the optional attributes that you might find on requests:

- `referrer`: This attribute is present in facet requests to denote the requesting app and is of the form { "app": "app_name" }
- `source`: The source path of the facet. This attribute is only present in the requests that belong to a facet.
- `entity`: Set to true if the source attribute is RID.

## Action List

| #  | App        | Description                                 | Action                                  | Extra            | Notes                   |
|----|------------|---------------------------------------------|-----------------------------------------|------------------|-------------------------|
| 1  | Treeview   | Fetching the filter data                    | facet                                   |                  |                         | 
| 2  | Treeview   | Fetching the parent-child info to build tree| main                                    |                  |                         |
| 3  | Treeview   | Fetching the isolated nodes                 | isolated                                |                  |                         |
| 4  | Treeview   | Fetching the annotated data for specimen    | annotation                              |                  |   the table should be specimen_expression with facet specimen_RID. The syntax can follow recordset                      | 
|    |            |                                             |                                         |                  |                         |
| 5  | Heatmap    | Schema read                                 | model/read                                    | source           |                         |
| 6  | Heatmap    | Main Array_Data read on load                | main                                    |            |                         |
| 7  | Heatmap    | Subsequent reads to get all array data                | page                                    |            |                         |
|    |            |                                             |                                         |                  |                         |
| 8  | Boolean Search| Load facet options for different sources | facet                                   | referrer source | Follow recordset facet                 |
|    |            |                                             |                                         |                  |                         |