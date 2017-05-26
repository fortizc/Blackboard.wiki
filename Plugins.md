There are three types of plugins

### Type plugins
These plugins provide information of how a value must be interpreted or if some conversion is required they can do it. For example, can used to avoid operate different units (i.e KM can not be added to hours), allow quick conversions between compatible types (hours and minutes) etc. Type plugins can be called from inside of the Operator plugins and using a type name like `KM`, `USD`, etc to be invoked. One type plugin can register one or more type names.

### Operators plugins
These plugins represent an operation like sum, multiplication, etc require two values and a keyword, for example, a sign (like +, -, etc) or words to create plugins like ```10m to KM```. An operator plugin is called using its keyword and more than one keyword can be registered by one plugin.

### Function plugins
These type of plugins are explicit calls to functions, for example, sin(), cos(), etc.