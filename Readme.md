# AutoFill

AutoFill adds an Excel data fill like option to [DataTables](https://datatables.net/) so you can click and drag over multiple cells, filling in information over the selected cells including incrementing numbers as needed.


## Installation

The primary way to obtain AutoFill is to use the [DataTables download builder](//datatables.net/download/) and select the "AutoFill" option, along with any other components (and styling) you want to use in your tables.

The download builder provides instructions for how to use the software via the [DataTables CDN](https://cdn.datatables.net), or via a package manager such as NPM ([`datatables.net-autofill`](https://www.npmjs.com/package/datatables.net-autofill)).

See the [documentation](https://datatables.net/manual/extensions/autofill/installation) for full details.


## Basic usage

AutoFill is initialised using the `autoFill` option in the DataTables constructor. Further options can be specified using this option as an object - see the documentation for details. For example:

```js
new DataTable('#myTable', {
    autoFill: true
});
```


## Documentation / support

* [Documentation](https://datatables.net/manual/extensions/autofill/)
* [DataTables support forums](http://datatables.net/forums)


## GitHub

If you fancy getting involved with the development of AutoFill and help make it better, please refer to its [GitHub repo](https://github.com/DataTables/AutoFill)

