cmake_minimum_required(VERSION 3.10)
project(ros2_conveyorbelt)

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(conveyorbelt_msgs REQUIRED)

# Harmonic uses gz names with version 8:
find_package(gz-sim8 REQUIRED)
find_package(gz-math7 REQUIRED)         # optional, but common
find_package(gz-transport13 REQUIRED)   # optional if you use gz transport

add_library(ros2gz_conveyorbelt_system SHARED
  src/ros2gz_conveyorbelt_system.cpp
)

target_include_directories(ros2gz_conveyorbelt_system PUBLIC include)

target_link_libraries(ros2gz_conveyorbelt_system
  gz-sim8::gz-sim8
  gz-math7::gz-math7
  gz-transport13::gz-transport13
)

ament_target_dependencies(ros2gz_conveyorbelt_system
  rclcpp
  conveyorbelt_msgs
)

ament_export_libraries(ros2gz_conveyorbelt_system)

install(TARGETS ros2gz_conveyorbelt_system 
  LIBRARY DESTINATION lib/${PROJECT_NAME}
)

install(DIRECTORY include/ 
  DESTINATION include
)

ament_environment_hooks("${CMAKE_CURRENT_SOURCE_DIR}/hooks/${PROJECT_NAME}.dsv.in")
ament_environment_hooks("${CMAKE_CURRENT_SOURCE_DIR}/hooks/${PROJECT_NAME}.sh.in")

ament_package()