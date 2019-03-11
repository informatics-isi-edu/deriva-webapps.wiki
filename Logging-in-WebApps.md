This page borrows information from the corresponding wiki page in the chaise repo. Click [here](https://github.com/informatics-isi-edu/chaise/wiki/Logging) for more details.

## Attributes
The following are the default attributes that you can find on all the requests:

- `cid`: The app name (record, recordset, recordedit).
- `wid`: The window id (randomly generated).
- `pid`: The page id (randomly generated).
- `schema_table`: The `schema:table` combination.
- `action`: A pre-defined string that implies what the request was for. Refer to [the action list](https://github.com/informatics-isi-edu/chaise/wiki/Logging#action-list) for more information.

| #  | App        | Description                                 | Action                                  | Extra            | Notes                   |
|----|------------|---------------------------------------------|-----------------------------------------|------------------|-------------------------|
| 1  | Treeview   | Fetching the filter data                    | treeview/stage                          |                  |                         |
| 2  | Treeview   | Fetching the tree nodes                     | treeview/tree                           |                  |                         |
| 3  | Treeview   | Fetching the isolated nodes                 | treeview/isolated                       |                  |                         |
| 4  | Treeview   | Fetching the annotated information          | treeview/annotations                    |                  |                         |