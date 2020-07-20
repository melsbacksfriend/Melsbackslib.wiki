# inifile

included in Melsbackslib/filefmt/ini.h

this class is for working with .ini files.  

## Member Functions

* std::string getval(const char* inipath, const char* group, const char* var)
returns an std::string containing a value of a variable in an .ini.  
inipath = path to file
group = group of variables (thing in square brackets)
var = name of variable
* void setval(const char* inipath, const char* group, const char* var, const char* val)
sets the value of a variable REQUIRES THAT THE VARIABLE EXISTS!  
inipath, group and var are the same args as before.  
val = what you want to set the value to.  
* void addgroup(const char* inipath, const char* group)
adds a group of variables to the .ini
inipath and group are the same args as before. 
* void addval(const char* inipath, const char* group, const char* var, const char* val)
adds a variable and value to .ini
inipath, group, var and val are the same args as before.  