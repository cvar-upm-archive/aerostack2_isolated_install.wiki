#Complete with context

# Minimun tests

In order to add a new package into Aerotack2 some test must be done.

## Style tests

A style and cpp check must be done 

For configuring style tests, this must be added on the CMakeList.txt 

```
if(BUILD_TESTING)

  find_package(ament_cmake_cppcheck REQUIRED)
  find_package(ament_cmake_clang_format REQUIRED)
  
  ament_cppcheck(src/ include/ tests/)
  ament_clang_format(src/ include/ tests/)

endif()

```

if ament clang format test fails you can autoformat the code using :
```
$ ament_clang_format ./src/ ./include/ ./tests/ --reformat
```



To run these tests:

```
$ colcon test 
```
