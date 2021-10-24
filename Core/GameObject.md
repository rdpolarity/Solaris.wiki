# Description
- Provide details of a placed data solaris heads on maps.
- Abstract class intended to be implemented
- Will use the class name as an ID in order to associate the json data with this exact object when parsed
- `Icon property` can set the skin head data
- `fun onParse()` ran when parsed
	- Here you can attach or spawn [[GameBehaviour]] objects

# Properties/Variables
- var name : String *required*
- var description : String *required*
- var icon : String *required*
- var components : Array<[[GameBehaviour]]>

# Methods
- onParse() *base will start all the*
- serialize() *turns data into json string*
- onStart() *runs all components*