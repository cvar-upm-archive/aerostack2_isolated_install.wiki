#Complete with context

# Minimun tests

In order to add a new package into Aerotack2 some test must be done.

## Style tests

A Cpp style check must be done in order to use the same style through all the packages 

For configuring style tests, this must be added on the ```CMakeList.txt``` 

```
if(BUILD_TESTING)

  find_package(ament_cmake_cppcheck REQUIRED)
  find_package(ament_cmake_clang_format REQUIRED)
  
  ament_cppcheck(src/ include/ tests/)
  ament_clang_format(src/ include/ tests/)

endif()

```

Also this packages must be added on the ```package.xml```


```
  <test_depend>ament_lint_auto</test_depend>
  <test_depend>ament_cmake_clang_format</test_depend>
  <test_depend>ament_cmake_cppcheck</test_depend>

```


if ament clang format test fails you can autoformat the code using :
```
$ ament_clang_format ./src/ ./include/ ./tests/ --reformat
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

# configure Tests 

enable_testing()

# Add all tests required 
add_executable(FOO_TEST_1 ./tests/foo_test_1.cpp)
target_link_libraries(FOO_TEST_1 gtest_main ${PROJECT_DEPENDENCIES})

add_executable(FOO_TEST_2 ./tests/foo_test_2.cpp)
target_link_libraries(FOO_TEST_2 gtest_main ${PROJECT_DEPENDENCIES})

# add tests into gtest discovery process
gtest_discover_tests(FOO_TEST_1)
gtest_discover_tests(FOO_TEST_2)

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
 