# Matrix app

We would like to turn the existing mousematrix app in Facebase and turn it into a matrix app that can be used in all deployments.

## Background info

In a nutshell, mousematrix captures the available `datasets` for a combination of `x`, `y`, and `z` attributes. `x` and `z` are presented as rows and columns of the matrix, and different `z`s are displayed using colors in each cell of the matrix. Other than just showing the available datasets, clicking on labels and cells will take the users to the recordset app with appropriate facets (depending on where the user clicked).

### Current configuration

The current mousematrix is [a JavaScript file]((https://github.com/informatics-isi-edu/facebase-www/blob/master/www/js/mousematrix.js)) that can be included in any deployments.

It assumes that a container with the following content is part of the DOM:

```html
<div class="<matrixContainer>">
  <!-- this will be overwritten by mousematrix.js -->
  <style class="mousematrix-styles"></style>
  <div class="experiment-table"></div>
</div>
```

The expected configuration is an array of objects called `inputs`, where each element in the array represent a matrix. This was mainly done to allow multiple mousematrix instances on the page.

The following are the expected properties and their purpose:

- `matrixContainer`: The CSS selector of the matrix container.
- `catalogId`, `schemaName`, `tableName`: The `dataset` table information. 
- `xURL`: Used for fetching the possible values of the `x` label. The URL is supposed to return `id` and `title` columns, where `title` is displayed to the users, and `id` is used for creating the facet. 
- `yURL`: The same as above but for the `y` label.
- `zURL`: The same as above but for the `z` label (displayed at the bottom of the matrix).
- `xyzsURL`: Used for creating the cell data. The URL must return an array of `zid`s for each combination of `xid` and `yid`s. In other words, group by `xid` and `yid` and return array aggregate of `zid`s.
- `xSource`:  Used for generating the facet blobs. The source path from the `dataset` table to the `xid` column.
- `xFacetColumn`: Used for generating facet blobs. The column that the facet filter should be applied to (for `x` table).
- `ySource`:  Used for generating the facet blobs. The source path from the `dataset` table to the `yid` column.
- `yFacetColumn`: Used for generating facet blobs. The column that the facet filter should be applied to (for `y` table).
- `zSource`:  Used for generating the facet blobs. The source path from the `dataset` table to the `zid` column.
- `zFacetColumn`: Used for generating facet blobs. The column that the facet filter should be applied to (for `z` table).


For example, assume the simple case that we have a table `dataset` that has `x`, `y`, and `z` columns. The configuration would be like the following:

```js
var inputs = [{
  "tableName": "dataset",
  "xURL": "/ermrest/catalog/1/attribute/schema:dataset/id:=x,title:=x",
  "yURL": "/ermrest/catalog/1/attribute/schema:dataset/id:=y,title:=y",
  "zURL": "/ermrest/catalog/1/attribute/schema:dataset/id:=z,title:=z",
  "xyzsURL": "/ermrest/catalog/1/attributegroup/schema:dataset/xid:=x,yid:=y;zid:=array(z)",
  "xSource": ["x"],
  "xFacetColumn": "x",
  "ySource": ["y"],
  "yFacetColumn": "y",
  "zSource": ["z"],
  "zFacetColumn": "z",
  "catalogId": "1",
  "schemaName": "schema",
  "tableName": "dataset",
  "matrixContainer": ".mousematrix-container"
}]

```


## Plans to improve

As you can see, the mousematrix is not making any assumptions about the model. We should be able to change the configuration and make it work on any other tables.

In the following, I'll summarize the effort needed to improve the mousematrix:




### Phase 1 (moving to deriva-webapps)

Since our plan is to eventually use mousematrix in other deployments, we should first move the app to deriva-webapps. We don't necessarily need to rewrite it or change it to use AngularJS. Our initial goal is to just move it. So in summary we should,

1. Create a `matrix` folder and move the `mousematrix.js` to there.
2. Just like other deriva-webapps create a HTML page that includes the proper dependencies.
3. Change how configuration is done to be aligned with other deriva-webapps.
4. Include the matrix in an iframe in Facebase.



### Phase 2 (add species selector)

I think facebase wants to add a selector that allows users to change from mouse to other species. This would potentially be useful for other deployments as well. The main issue with this feature is how the current configuration works. The current configuration doesn't make any assumption about the model or data. But this picker would add some assumptions. This requires more thought but we should potentially be able to do the same thing that we've done in plot app and treeview app. We could implement the selector in a way that it creates a templating language. And then allow the existing config properties to use these template variables. **Require more info**


### Phase 3 (React migration)

Just like all the other deriva webapps, we should eventually change the implementation of matrix to the newer technology. The current implementation is using jQuery. Migrating it to a proper React component shouldn't be difficult. 