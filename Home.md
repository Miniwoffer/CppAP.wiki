## Welcome to the CppAP wiki!

***
sample code:
``` cpp
    auto flags = CppAP::make_flag_map();
    auto arguments = CppAP::make_argument_map();

    //creates values at test and Mystring, by trying to access it.
    (*flags)["test"];
    (*arguments)["MyString"];

    if (CppAP::parse_arguments(argc, args, arguments, flags)) {
        //prints values, if no invalid argument was given.
        std::cout << "test=" << (*flags)["test"] << std::endl;
        std::cout << "MyString=" << (*arguments)["MyString"] << std::endl;
    }
    return 0 
```



All functions are defined and implemented in CppAP_library.hpp

## functions:
[make_flag_map](#make_flag_map)

[make_argument_map](#make_argument_map)

[print_help](#print_help)

[parse_arguments](#parse_arguments)


***

# make_flag_map

<a name="make_flag_map"></a>
``` cpp
std::shared_ptr<std::map<std::string, bool>>  make_flag_map()
```

Returns an empty std::shared_ptr<std::map<std::string,bool>>


# make_argument_map

<a name="make_argument_map"></a>
``` cpp
std::shared_ptr<std::map<std::string, std::string>>  make_argument_map()
```

Returns an empty std::shared_ptr<std::map<std::string,std::string>>


# print_help

<a name="print_help"></a>
``` cpp
void  print_help(arguments, flags)
```
Prints out the values you set for arguments and flags, example output
```
-------------------- FLAGS --------------------
-flag1
-flag2
------------------ Arguments -------------------
argument1=<value>
argument2=<value>
```

# parse_arguments

<a name="parse_arguments"></a>
``` cpp
void parse_arguments(argc, args, arguments, flags)
```

parses and sets values in arguments and flags

