* Prefer simpler code, only complicate things when necessary
* Use snake case (eg. name_of_variable, name_of_method())
* Member variable names should start with underscore (eg. _member_variable)
* Prefer using curly braces (uniform initialization) whenever possible.
* Make all constructors explicit, unless there is a reason for implicit conversion (make sure to think it trough)
* Explicitly write rule of five even they are all default
* Make destructor virtual in case of inheritance
* Prefer using STL functions and classes over making your own or using them from some other library
* Prefer using STL over third party libraries, (use them only when necessary, eg. boost::asio, json,...)
* Use tab instead of spaces for indentation
* Even if "if-else" statement has only one line use curly braces
* Prefer using inplace construction (eg. emplace, emplace_back,...) whenever possible
* Whenever possible use perfect forwarding
* Use templates as much as possible (but don't overuse them) to make code as generic as possible (but not too generic)
* Strongly type everything, and avoid implicit conversions
* Prefer using std::string_view over std::string
* Make member functions constexpr and noexcept whenever possible
* Write clean code but don't relay on the code being self-explanatory, have a short comment on each function and variable
* Make comments short, simple and easy to understand. Only explicitly explain things that would not be obvious
* Don't over comment (eg. comment before each line)