include_directories ("${PROJECT_SOURCE_DIR}/lib")

IF(BUILD_SHARED_LIBS AND MSVC)
 REMOVE_DEFINITIONS(-DDLL_EXPORT)
 REMOVE_DEFINITIONS(-DDLL_UDUNITS2)
ENDIF()


link_directories(${PROJECT_BINARY_DIR}/lib)

set(udunits2_SRC udunits2.c)

# We need to implement our own getopt if using Visual Studio.
IF(MSVC)
   set(udunits2_SRC ${udunits2_SRC} XGetOpt.c XGetOpt.h)
ENDIF()


add_executable(udunits2 ${udunits2_SRC})

target_link_libraries(udunits2 libudunits2)
IF(MSVC)
    SET_TARGET_PROPERTIES(udunits2 PROPERTIES LINK_FLAGS_DEBUG
    " /NODEFAULTLIB:MSVCRT"
    )
ENDIF()

##
# Tests of the command-line program.  PASS_REGULAR_EXPRESSION is matched
# against stdout and stderr together, and the exit status is then ignored.
##
set(udunits2_XML ${PROJECT_SOURCE_DIR}/lib/udunits2.xml)

# An unknown unit must be reported; the library emits no message for it.
add_test(NAME cliUnknownInputUnit
    COMMAND udunits2 -A -H xyzzy -W m ${udunits2_XML})
set_tests_properties(cliUnknownInputUnit PROPERTIES
    PASS_REGULAR_EXPRESSION "Don't recognize input unit: \"xyzzy\"")

add_test(NAME cliUnknownOutputUnit
    COMMAND udunits2 -A -H m -W xyzzy ${udunits2_XML})
set_tests_properties(cliUnknownOutputUnit PROPERTIES
    PASS_REGULAR_EXPRESSION "Don't recognize output unit: \"xyzzy\"")

# A valid conversion still prints its result.
add_test(NAME cliConversion
    COMMAND udunits2 -A -H km -W m ${udunits2_XML})
set_tests_properties(cliConversion PROPERTIES
    PASS_REGULAR_EXPRESSION "1 km = 1000 m")

# The documentation is in multiple texinfo(5) format files
texi_doc(udunits2prog.texi ${CMAKE_SOURCE_DIR}/COPYRIGHT)

install(TARGETS udunits2 DESTINATION bin)
