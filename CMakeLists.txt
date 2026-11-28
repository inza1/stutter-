cmake_minimum_required(VERSION 3.22)
project(InzaOsiris VERSION 1.0.0)
set(CMAKE_CXX_STANDARD 17)

include(FetchContent)
FetchContent_Declare(JUCE GIT_REPOSITORY https://github.com/juce-framework/JUCE.git GIT_TAG 7.0.12 GIT_SHALLOW ON)
FetchContent_MakeAvailable(JUCE)

if(APPLE)
  set(INZA_FORMATS VST3 AU Standalone)
else()
  set(INZA_FORMATS VST3 Standalone)
endif()

juce_add_plugin(InzaOsiris
  COMPANY_NAME "Inza Tools"
  PLUGIN_MANUFACTURER_CODE Inza
  PLUGIN_CODE Osir
  FORMATS ${INZA_FORMATS}
  PRODUCT_NAME "Inza General Osiris"
  IS_SYNTH FALSE
  NEEDS_MIDI_INPUT TRUE
  NEEDS_MIDI_OUTPUT FALSE
  COPY_PLUGIN_AFTER_BUILD FALSE
  AU_MAIN_TYPE kAudioUnitType_Effect
  VST3_CATEGORIES Fx)

juce_generate_juce_header(InzaOsiris)
target_sources(InzaOsiris PRIVATE Source/PluginProcessor.cpp Source/PluginEditor.cpp)
target_compile_definitions(InzaOsiris PUBLIC JUCE_WEB_BROWSER=0 JUCE_USE_CURL=0 JUCE_VST3_CAN_REPLACE_VST2=0)
target_link_libraries(InzaOsiris
  PRIVATE juce::juce_audio_utils juce::juce_dsp
  PUBLIC juce::juce_recommended_config_flags juce::juce_recommended_lto_flags juce::juce_recommended_warning_flags)
