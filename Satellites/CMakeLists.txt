find_package(Qt5 COMPONENTS Widgets Network REQUIRED)

add_executable(Satellites
    main.cpp
    
    
    "satellites_window.cpp"
    "satellites_window.h"
)

target_link_libraries(Satellites
    PRIVATE
        Qt5::Widgets
        Qt5::Network
)
