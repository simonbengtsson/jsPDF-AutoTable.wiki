All options for the plugin are listed below with there default values and explanations

    var defaultOptions = {
        margins: {right: 40, left: 40, top: 50, bottom: 40},
        overflow: 'ellipsize', // false, ellipsize or linebreak (false passes the raw text to renderCell)
        width: "full|optimal|number",
        pageBreak: "always|avoidSplit|never",
        widths: {id: "fixed", desc: "auto", "email": 150},
        style: {}, // See styling page for all styling options
        drawHeader: function (pageNumber, settings) {},
        drawFooter: function (lastCellPos, pageNumber, settings) {},
        drawHeaderCell: function (key, value, settings) {},
        drawCell: function (key, value, row, settings) {},
    }