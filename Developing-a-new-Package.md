#Complete with context

# Minimun tests

In order to add a new package into Aerotack2 some test must be done.

## Style tests

A Cpp style check must be done in order to use the same style through all the packages.
Each package must have the same ```.clang-format``` file [[link]](https://github.com/aerostack2-developers/as2_node_template/blob/main/.clang-format).

For configuring style tests, this must be added on the ```CMakeList.txt``` 

```
if(BUILD_TESTING)

  find_package(ament_cmake_cppcheck REQUIRED)
  find_package(ament_cmake_clang_format REQUIRED)
  
  ament_cppcheck(src/ include/ tests/)
  ament_clang_format(src/ include/ tests/ --config ${CMAKE_CURRENT_SOURCE_DIR}/.clang-format)

endif()

```

Also, these packages must be added to the ```package.xml```

```
  <test_depend>ament_cmake_clang_format</test_depend>
  <test_depend>ament_cmake_cppcheck</test_depend>

```


if ament clang format test fails you can autoformat the code using :
```
$ ament_clang_format ./src/ ./include/ ./tests/ --reformat --config .clang-format
```

## Functional Tests

In aerostack2 we use googletest (GTest) library to perform unit tests across the packages.
GTest complete documentation about how to write your own unit tests can be found at:
https://github.com/google/googletest

In order to compile this tests some lines must be added into a **NEW** ```CMakeLists.txt``` file located in a ```tests/``` folder.

```
# Add gtest dependencies and install them if they are not already installed


find_package(gtest QUIET)
if (${Gtest_FOUND})
  MESSAGE(STATUS "Found Gtest.")
else (${Gtest_FOUND})
  MESSAGE(STATUS "Could not locate Gtest.")
  include(FetchContent)
  FetchContent_Declare(
    googletest
    URL https://github.com/google/googletest/archive/609281088cfefc76f9d0ce82e1ff6c30cc3591e5.zip
  )
  # For Windows: Prevent overriding the parent project's compiler/linker settings
  set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
  FetchContent_MakeAvailable(googletest)

endif(${Gtest_FOUND})

include(GoogleTest)

enable_testing()
# find all *.cpp files in the tests directory

file(GLOB TEST_SOURCES tests/*.cpp )

# create a test executable for each test file
foreach(TEST_SOURCE ${TEST_SOURCES})

  get_filename_component(_src_filename ${TEST_SOURCE} NAME)
  string(LENGTH ${_src_filename} name_length)
  math(EXPR final_length  "${name_length}-4") # remove .cpp of the name
  string(SUBSTRING ${_src_filename} 0 ${final_length} TEST_NAME)
  
  add_executable(${TEST_NAME}_test ${TEST_SOURCE})
  ament_target_dependencies(${TEST_NAME}_test  ${PROJECT_DEPENDENCIES})
  target_link_libraries(${TEST_NAME}_test gtest_main ${PROJECT_NAME})

  # add the test executable to the list of executables to build
  gtest_discover_tests(${TEST_NAME}_test)

  endforeach()

```

In order to link this ```./tests/CMakeLists.txt``` file into the ```CMakeLists.txt``` file of the package, the following line must be added:

```
if(BUILD_TESTING)
  # all the other tests
  include(./tests/CMakeLists.txt)
endif()
```


## Run tests
To run these tests:

```
$ colcon test 
```

# Package architecture.

Every new package should have the following architecture:

```
/package_name
  /include
    /package_name
      header_files(.hpp)
  /launch
  /src
    implementation_files(.cpp)
    main_files(.cpp)
  /tests
    CMakeLists.txt
    test_files(.cpp)
  CmakeLists.txt
  package.xml
  Readme.md
  .gitignore
```