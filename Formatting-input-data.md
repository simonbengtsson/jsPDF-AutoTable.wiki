### Array data format
This is the simplest and most concise way of drawing a table.

    var cols = ["Header 1", "Header 2", "Header 3"];
    var data = [
        ["Data 1", "Data 2", "Data 3"],
        ["Info 1", "Info 2", "Info 3"],
        ["Thing 1", "Thing 2", "Thing 3"]
    ];
        
    var doc = new jsPDF('p', 'pt');
    doc.autoTable(cols, data);
    doc.save("table.pdf");

## Object only data format
It can be useful to draw a table from a single object if you get the data from an api or similar. The headers will be the first object's keys.

    var data = [{
        "Header 1": "Data 1",
        "Header 2": "Data 2",
        "Header 3": "Data 3",
    }, {
        "Header 1": "Info 1",
        "Header 2": "Info 2",
        "Header 3": "Info 3",
    }, {
        "Header 1": "Thing 1",
        "Header 2": "Thing 2",
        "Header 3": "Thing 3",
    }];
    var doc = new jsPDF('p', 'pt');
    doc.autoTable(false, data);
    doc.save("table.pdf");



## Object data format
Internally the data will always have this form which is important to know if you want to override the `renderCell` or `renderHeader` functions. This is also the most performance effective way of drawing a table as no transformation of the input data has to be done.

    var cols = [
        {title: "Header 1", key: "header1"},
        {title: "Header 2", key: "header2"},
        {title: "header 3", key: "header2"}
    ];
    
    var data = [{
        "header1": "Data 1",
        "header2": "Data 2",
        "header3": "Data 3",
    }, {
        "header1": "Info 1",
        "header2": "Info 2",
        "header3": "Info 3",
    }, {
        "header1": "Thing 1",
        "header2": "Thing 2",
        "header3": "Thing 3",
    }];