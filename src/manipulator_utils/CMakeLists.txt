cmake_minimum_required(VERSION 3.20)
project(manipulator_utils)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
# uncomment the following section in order to fill in
# further dependencies manually.
# find_package(<dependency> REQUIRED)

find_package(rclcpp REQUIRED)
find_package(manipulator_msgs REQUIRED)
find_package(tf2 REQUIRED)

add_executable(angle_conversion src/angle_conversion.cpp)
target_link_libraries(angle_conversion
  rclcpp::rclcpp
  tf2::tf2
  ${manipulator_msgs_TARGETS}
)

install(TARGETS
  angle_conversion
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()
