cmake_minimum_required(VERSION 3.22)
project(MONOLITH VERSION 1.0.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set_property(GLOBAL PROPERTY USE_FOLDERS ON)

# 9.0.7 incluye parches de seguridad (tambien VST3): -DMONOLITH_JUCE_TAG=9.0.7
set(MONOLITH_JUCE_TAG "9.0.6" CACHE STRING "Version de JUCE")

include(FetchContent)
FetchContent_Declare(JUCE
    GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
    GIT_TAG ${MONOLITH_JUCE_TAG}
    GIT_SHALLOW TRUE)
FetchContent_MakeAvailable(JUCE)

juce_add_plugin(MONOLITH
    PRODUCT_NAME "MONOLITH"
    COMPANY_NAME "Monolith Audio"
    PLUGIN_MANUFACTURER_CODE Mnla
    PLUGIN_CODE Mnlt
    FORMATS VST3 Standalone
    VST3_CATEGORIES Fx Distortion
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE)

target_sources(MONOLITH PRIVATE Source/PluginProcessor.cpp Source/PluginEditor.cpp)
target_include_directories(MONOLITH PRIVATE Source)

target_compile_definitions(MONOLITH PUBLIC
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0)

if(MSVC)
    target_compile_options(MONOLITH PRIVATE /utf-8)
endif()

target_link_libraries(MONOLITH
    PRIVATE
        juce::juce_audio_utils
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags)
