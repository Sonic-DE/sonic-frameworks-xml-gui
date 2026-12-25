
find_package(Qt6 ${REQUIRED_QT_VERSION} CONFIG REQUIRED Xml Test)

include(ECMAddTests)

add_library(xmlgui_autotests_logging STATIC sonic_logging_component.cpp)
target_link_libraries(xmlgui_autotests_logging PUBLIC Sonic::Logging)
link_libraries(xmlgui_autotests_logging)

if (HAVE_QTDBUS)
    add_definitions(-DWITH_QTDBUS)
endif()

ecm_add_tests(
   kactioncategorytest.cpp
   kactioncollectiontest.cpp
   LINK_LIBRARIES Qt6::Test KF6::XmlGui
)
ecm_add_tests(
   kmainwindow_unittest.cpp
   ktoolbar_unittest.cpp
   ktooltiphelper_unittest.cpp
   kxmlgui_unittest.cpp
   GUI
   LINK_LIBRARIES Qt6::Test KF6::IconThemes KF6::XmlGui
)

ecm_add_test(ktoolbareditortest.cpp
   GUI
   LINK_LIBRARIES Qt6::Test KF6::XmlGui KF6::I18n
)

set_tests_properties(ktoolbar_unittest PROPERTIES RUN_SERIAL TRUE) # it wipes out ~/.qttest/share
