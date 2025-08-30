# Table Editor

This library provides methods for editing json objects using a columnspecs object to define rules for input/display of columns of a table.

The alternative methods are:
|Method|Description|
|------|-----------|
|tableeditor|Data is presented in a grid edited in situ, header row then multiple data rows|
|namevalue|A single instance of an object is presented as name-value pairs, header (name) is the first column, value is the second column, units and help can follow on|
|formseditor|Derived from tableeditor, but using a flex-grid layout every value with header above|

## Usage 

Each method has its own javascript file which needs to be included as a script element in the head of the html page its used in. Examples given here assumes that this library is included in the directory table_editor of the referring web page.

### Simple Usage example - TableEditor

First some skeleton html for a page
```html
<head>
.....
<script src="table_editor/tableeditor.js" ></script>
<script src="editing_script.js></script>
.....
</head>
<body onload="onload();" >
    ....
    <div id="editor_div"></div>
    ....
</body>
```
The associated javascript to implement a simple table with 3 columns
```js
let table = null;
async function onload(){
    // This is a function you need to implement to get a suitable json object
    let simpleobject = await get_simpleobject();
    // With tableeditor method simpleobject should be an object with column objects keyed by rowid
    // e.g.
    // {1:{code:'E04003192', name:'Ashcombe CP',sightings:3},
    //  2:{code:'E04003193": name:'Ashton CP', sightings:1},
    //  .....
    // }
    // Columnspecs give rules to determine how each field is presented
    let columnspecs = {
        code: {
            header: 'Code',
            type: 'literal',
            width: '50px',
            size: 10,
        },
        // code is a read only field which is read from simpleobject, shown 50px wide with up to 10 characters
        name: {
            header: 'Name',
            type: 'literal',
            width: '100px',
            size: 30,
        },
        // name is another read only field which is read from simpleobject, shown 100px wide with up to 30 
        // characters.
        sightings:{
            header: 'Sightings',
            type: 'text',
            checkNumber:true,
            width: '50px',
            size: 10
        }
        // sightings is a number input field which is shown 50px wide and up to 10 characters long.
    }
    // Options control general things that can happen for the editor panel.
    // 
    const options = {
        norowid: true,   // rowid is not shown
        nodelete: true,  // rows cannot be deleted
        totals: [sightings], // A totals row is shown under the sightings column
        rowlimit: Object.keys(simpleobject).length // stops new rows being added to simpleobject
    };
    table = createTableEditor('editor_div', simpleobject, columnspecs, 
                function(tableobj){
                    // The current value of tableobj (simpleobject) is passed here so that
                    // you can do any consequential updates and save it locally so work isn't lost.
                }), options , true);
}
async function on_submit(){
    // when the page is saved get the current object from table and save it 
    // simplest possible implementation shown here
    await set_simpleobject(table.tableobj);
}
```

### Table create functions

in <script src="table_editor/tableeditor.js">

function **createTableEditor**(tableid, tableobj, columnspecs, saveobj, options, show);

Create and manage a row and grid style editor.

|argument|Description|
|--------|-----------|
|tableid |ID of div to contain table editor|
|tableobj|Object to be edited|
|columnspecs|columnspecs - see below for description|
|saveobj|callback function that calls whenever a the object being edited changes|
|options|Options controlling general behaviour of the editor - see below|
|show|If true table is recalculated and shown when this is called, in tabbed forms it is often created for all forms and only shown when the tab is shown.|

in <script src="table_editor/namevalue.js">

function **createNameValueEditor**(tableid, rowobj, rowid, columnspecs, saveobj, options);

Create and manage a name value style editor.

|argument|Description|
|--------|-----------|
|tableid |ID of div to contain namevalue editor|
|rowobj|Object to be edited|
|columnspecs|columnspecs - see below for description|
|saveobj|callback function that calls whenever a the object being edited changes|
|options|Options controlling general behaviour of the editor - see below|

in <script src="table_editor/formseditor.js">

async function **createFormsEditor**(tableid, tableobj, columnspecs, saveobj, options, tooltips);

Create and manage a flex-grid based editor

|argument|Description|
|--------|-----------|
|tableid |ID of div to contain formseditor|
|tableobj|Object to be edited|
|columnspecs|columnspecs - see below for description|
|saveobj|callback function that calls whenever a the object being edited changes|
|options|Options controlling general behaviour of the editor - see below|

### columnspecs
colunspecs is a configuration object keyed by the ids of fields in rows being edited. Implementations are similar across editing functions, with some necessary differences.
|attribute|Description|
|---------|-----------|
|header   |Header to appear for field to be edited|
|type     |Type of html element to be used for field|
|         |Value|Meaning                            |
|         |-----|-----------------------------------|*
|         |literal|<td> populated from tableobj     |
|         |text   |input, picklist or calculation   |
|         |tooltip|                                 |
|         |check  |checkbox editable                |
|         |button |button associated with a callback|
|         |date   |datepicker                       |
|calculate|defines a function(rowobj,rowid) called to get value of cell|
|default  |default value of cell if not populated   |
|picklist |defines an object or function with keys as codes and objects with name property displayed in a an option. If defined as a function its arguments are rowobj, rowid and it returns a list object|
|prompt   |Additional value added to picklist with no value to enable a prompt to be entered|
|helperButton|An object with action function and optional condition| 
|divide    |Horizontal divider across *namevalue* table|
|textarea |Multi-row textarea in *namevalue* table     |

### options

|option|description |tableeditor|namevalue|formseditor|
|------|------------|-----------|---------|-----------|
|nowowid|Do not show rowid|Y|||
|rowid|Show rowid||Y||
|nodelete|Delete not allowed|Y||Y|
|rowlimit|Limit to number of rows that can be added|Y||Y|
|totals  |Array of column ids that show in totals row|Y||Y|
|ondelete|function called when a row is deleted      |Y||Y|
|headerdiv|div to contain headers of tables|Y|||
|noheader|Table doesn't have headers|Y|||
|bodyheight|Causes </div> to be added to html - use with caution!|Y|||
|widths|Array of 4 column width (header,value,units,?)||Y||
|helpmode|mode for help (context,???)|||Y| 
|noadd|No add button implemented|||Y|
|tablename|tablename|||Y|
|limitx|X limit of table extent|||Y|
