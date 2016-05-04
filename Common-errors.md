
## My Calendar doesn't display ##
These error is, probably, a config error. Check if your ```tmpl_path``` option is correct, and the tmpls are publics

## Tooltip is not a function ##
Tooltip is provided by bootstrap. Some old versions, uses ```attr``` and not ```tooltip```. If updated your bootstrap is not an option, you can change ```$('*[data-toggle="tooltip"]').tooltip({container: 'body'});``` for ```$('*[data-toggle="tooltip"]').attr({container: 'body'});```. More info [this issue](https://github.com/Serhioromano/bootstrap-calendar/issues/566)