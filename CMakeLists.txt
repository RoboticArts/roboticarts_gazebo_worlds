cmake_minimum_required(VERSION 3.8)
project(roboticarts_gazebo_worlds)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)

install(DIRECTORY
  models
  worlds
  DESTINATION share/${PROJECT_NAME}
)

if(BUILD_TESTING)

endif()

# Register hooks
ament_environment_hooks("${CMAKE_CURRENT_SOURCE_DIR}/env-hooks/roboticarts_gazebo_worlds.sh.in")

ament_package()
