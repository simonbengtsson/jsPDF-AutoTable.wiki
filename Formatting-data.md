There are three ways of formatting the input data which can be useful in different situations. **OBS!** These docs are a work in progress and contains some information only applicable for the unreleased version 2.0. 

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

### Object only data format
It can be useful to draw a table from a single object if you get the data from an api or similar. If you don't want any header simply set the columns parameter to false.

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
    doc.autoTable(data[0].keys(), data);
    doc.save("table.pdf");


### Object data format
Internally the data will always have this form which is important to know if you want to override the `drawCell` function. This is also the most performance effective way of drawing a table as no transformation of the input data has to be done.

Using this method you are also free to provide any additional information either for a column, row or cell. This information can you then use to provide dynamic styling in your overriden `drawCell` function.

    var cols = [
        {title: "Header 1", key: "header1"},
        {title: "Header 2", key: "header2"},
        {title: "header 3", key: "header2"}
    ];
    
    var data = [{
        "header1": {value: "Data 1", rowspan: 2, colspan: 2},
        "header2": "Data 2", // Will not be drawn (could be left out) as rowspan is set for 'header1' above
        "header3": "Data 3",
    }, {
        "header1": "Info 1", // Will not be drawn (could be left out) as colspan is set for 'header1' above
        "header2": {value: "Info 2", style: {background: "#eee", textAlign: "right", verticalAlign: "bottom"}},
        "header3": "Info 3",
    }, {
        "header1": "Thing 1",
        "header2": {value: "Thing 2", style: {fontSize: 8, fontFamily: "Helvetica", fontStyle: "italics"}},
        "header3": {value: "Thing 3", style: {padding: 0, borderColor: "#ddd", borderSize: 2}},
    }];