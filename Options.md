All options for the plugin are listed below with there default values and explanations

    var defaultOptions = {
        renderHeader: function (doc, pageNumber, settings) {},
        renderFooter: function (doc, lastCellPos, pageNumber, settings) {},
        renderHeaderCell: function (rect, key, value, settings) {},
        renderCell: function (rect, key, value, row, settings) {},
        margins: {right: 40, left: 40, top: 50, bottom: 40},
        overflow: 'ellipsize', // false, ellipsize or linebreak (false passes the raw text to renderCell)
        extendWidth: true,
        width: "full|optimal|number",
        pageBreak: "always|avoidSplit|never",
        widths: {id: "fixed", desc: "auto"},
        style: {} // See styling page for all styling options
    }