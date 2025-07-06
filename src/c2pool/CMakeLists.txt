# Enhanced C2Pool Components

# Hashrate Tracker Library
add_library(c2pool_hashrate
    hashrate/tracker.cpp
)
target_include_directories(c2pool_hashrate PUBLIC .)
target_link_libraries(c2pool_hashrate 
    btclibs
    core
    nlohmann_json::nlohmann_json
)

# Difficulty Adjustment Engine Library  
add_library(c2pool_difficulty
    difficulty/adjustment_engine.cpp
)
target_include_directories(c2pool_difficulty PUBLIC .)
target_link_libraries(c2pool_difficulty 
    btclibs
    core
    nlohmann_json::nlohmann_json
)

# Storage Manager Library
add_library(c2pool_storage
    storage/sharechain_storage.cpp
)
target_include_directories(c2pool_storage PUBLIC .)
target_link_libraries(c2pool_storage 
    core
    btclibs
)

# Enhanced Node Library
add_library(c2pool_node_enhanced
    node/enhanced_node.cpp
)
target_include_directories(c2pool_node_enhanced PUBLIC .)
target_link_libraries(c2pool_node_enhanced 
    ltc
    core
    c2pool_hashrate
    c2pool_difficulty
    c2pool_storage
    nlohmann_json::nlohmann_json
)

# Main refactored application
add_executable(c2pool_enhanced c2pool_refactored.cpp)
target_link_libraries(c2pool_enhanced 
    c2pool_node_enhanced
    core
    ltc
    nlohmann_json::nlohmann_json
    ${Boost_LIBRARIES}
)

# Original applications (kept for compatibility)
add_executable(c2pool_main c2pool.cpp)
target_link_libraries(c2pool_main core btclibs pool ltc sharechain)
target_link_libraries(c2pool_main nlohmann_json::nlohmann_json)

add_executable(test_ltc_node test_ltc_node.cpp)
target_link_libraries(test_ltc_node core btclibs pool ltc)
target_link_libraries(test_ltc_node nlohmann_json::nlohmann_json)

# add_executable(c2pool_temp c2pool_temp.cpp)
# target_link_libraries(c2pool_temp core btclibs pool ltc)
# target_link_libraries(c2pool_temp nlohmann_json::nlohmann_json)

add_executable(c2pool_node c2pool_node.cpp)
target_link_libraries(c2pool_node core btclibs pool ltc)
target_link_libraries(c2pool_node nlohmann_json::nlohmann_json)

add_subdirectory(ltc)