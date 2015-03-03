## Android
* Be able to override destination folder for some of the views (to handle specification like landscape, device size, ...) Maybe just use the qualifier -* at the end of the directory name ?
* Be able to specifiy multiple view for the same activity in order to handle landscape mode or different device size
* Be able to use Binding in resources ? Does it make senses ? (We already have it in case of Adapter ?)
* Allow binding in translation Uid or Key

## Current working change
* Global resources files (start with <Resources> tag)
* Custom attribute : 
    * CommandParameter : global parameter to associate with each command
    * \<event_name>.CommandParameter : parameter to associate with the command attached to \<event_name>