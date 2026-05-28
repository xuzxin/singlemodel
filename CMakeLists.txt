cmake_minimum_required(VERSION 3.4.1)
project(multhread_singlemodel)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -pthread")

set(THIRD_PARTY_ROOT ${CMAKE_CURRENT_SOURCE_DIR}/third_party)
set(MPP_ROOT ${THIRD_PARTY_ROOT}/mpp)
set(RKNN_ROOT ${THIRD_PARTY_ROOT}/rknn)
set(FFMPEG_ROOT ${THIRD_PARTY_ROOT}/ffmpeg-lite)
set(OPENCV_ROOT ${THIRD_PARTY_ROOT}/opencv4-1)

set(LIB_RKMPP ${MPP_ROOT}/lib/librockchip_mpp.so)
set(LIB_RKNN_RT ${RKNN_ROOT}/lib/librknnrt.so)

set(FFMPEG_LIBS
    ${FFMPEG_ROOT}/lib/libavcodec.so
    ${FFMPEG_ROOT}/lib/libavformat.so
    ${FFMPEG_ROOT}/lib/libavutil.so
    ${FFMPEG_ROOT}/lib/libswscale.so
)

set(OPENCV_LIBS
    ${OPENCV_ROOT}/lib/libopencv_core.so
    ${OPENCV_ROOT}/lib/libopencv_imgproc.so
    ${OPENCV_ROOT}/lib/libopencv_imgcodecs.so
    ${OPENCV_ROOT}/lib/libopencv_highgui.so
)

include_directories(
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${MPP_ROOT}/include
    ${RKNN_ROOT}/include
    ${FFMPEG_ROOT}/include
    ${OPENCV_ROOT}/include/opencv4
)

set(DEMO_LIB_DIR ${CMAKE_CURRENT_SOURCE_DIR}/lib)
file(GLOB DEMO_LIB_SOURCES ${DEMO_LIB_DIR}/*.cpp)

add_executable(myDemo
    ${DEMO_LIB_SOURCES}
    demo_multhread_decode_infer.cpp
)

target_link_libraries(myDemo
    ${LIB_RKMPP}
    ${LIB_RKNN_RT}
    ${FFMPEG_LIBS}
    ${OpenCV_LIBS}
)

set_target_properties(myDemo PROPERTIES
    BUILD_RPATH "${MPP_ROOT}/lib;${RKNN_ROOT}/lib;${FFMPEG_ROOT}/lib;${OPENCV_ROOT}/lib"
)
