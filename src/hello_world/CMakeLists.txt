cmake_minimum_required(VERSION 3.0.2)
project(hello_world)

find_package(catkin REQUIRED COMPONENTS
  roscpp
  rospy
  std_msgs
)

catkin_package(
  CATKIN_DEPENDS roscpp rospy std_msgs
)

include_directories(
  ${catkin_INCLUDE_DIRS}
)

# 仅保留这4行，绝对不重复！
add_executable(hello_world_pub src/hello_world_pub.cpp)
target_link_libraries(hello_world_pub ${catkin_LIBRARIES})

add_executable(hello_world_sub src/hello_world_sub.cpp)
target_link_libraries(hello_world_sub ${catkin_LIBRARIES})