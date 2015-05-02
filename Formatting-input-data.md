Array data format

    var cols = ["Header 1", "Header 2", "Header 3"];
    var data = [
        ["Data 1", "Data 2", "Data 3"],
        ["Info 1", "Info 2", "Info 3"],
        ["Thing 1", "Thing 2", "Thing 3"]
    ];
        
    var doc = new jsPDF('p', 'pt');
    doc.autoTable(cols, data);
    doc.save("table.pdf");

Object only data format

    var data = [
        ["Data 1", "Data 2", "Data 3"],
        ["Info 1", "Info 2", "Info 3"],
        ["Thing 1", "Thing 2", "Thing 3"]
    ];
    var doc = new jsPDF('p', 'pt');
    doc.autoTable(false, data);
    doc.save("table.pdf");

Object data format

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

Internally the data will always have this form which is important to know if you want to override the `renderCell` or `renderHeader` functions. This is also the most performance effective as no transformation of the input data has to be done.