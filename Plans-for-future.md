## Android
* Be able to override destination folder for some of the views (to handle specification like landscape, device size, ...) Maybe just use the qualifier -* at the end of the directory name ?
* Be able to specifiy multiple view for the same activity in order to handle landscape mode or different device size
* Be able to use Binding in resources ? Does it make senses ?
* Allow binding in translation Uid or Key

## Current working change
* Check AbstractTemplateSelector for ViewHolderFactory hard coded name + namespace
* Remove \ from \{ attribute value if its the start character, it's used to escape the bracket to not be considered as a binding expression
* Create DataTemplate class for resources instead of just returning Resource.Id.*DataTemplateId* => can associate ViewHolder (at least type) with it ?