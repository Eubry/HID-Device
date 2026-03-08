idf_component_register(SRCS "main.cpp" "lib/Counter/Counter.cpp"
                    INCLUDE_DIRS "." "lib/Counter"
                    REQUIRES esp_timer)
