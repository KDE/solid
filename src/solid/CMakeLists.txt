ecm_create_qm_loader(solid_QM_LOADER solid6_qt)

include(devices/CMakeLists.txt)

set(solid_LIB_SRCS ${solid_LIB_SRCS} ${solid_QM_LOADER})

set(solid_BUILD_INCLUDE_DIRS
    ${CMAKE_CURRENT_SOURCE_DIR}/..
    ${CMAKE_CURRENT_BINARY_DIR}/..
)
set(solid_PRIVATE_LIBS Qt6::Xml Qt6::Gui ${solid_OPTIONAL_LIBS})
if (HAVE_DBUS)
  list(APPEND solid_PRIVATE_LIBS Qt6::DBus)
endif()

# The library sources, compiled once for KF6Solid and for the static library of the tests.
add_library(KF6Solid_objects OBJECT ${solid_LIB_SRCS})
set_target_properties(KF6Solid_objects PROPERTIES POSITION_INDEPENDENT_CODE ON)
if (BUILD_SHARED_LIBS)
  # solid_export.h marks SOLID_EXPORT symbols for export, not import, when this is defined.
  target_compile_definitions(KF6Solid_objects PRIVATE KF6Solid_EXPORTS)
endif()
target_include_directories(KF6Solid_objects PUBLIC "$<BUILD_INTERFACE:${solid_BUILD_INCLUDE_DIRS}>")
target_link_libraries(KF6Solid_objects PUBLIC Qt6::Core PRIVATE ${solid_PRIVATE_LIBS})

add_library(KF6Solid $<TARGET_OBJECTS:KF6Solid_objects>)
target_include_directories(KF6Solid PUBLIC "$<BUILD_INTERFACE:${solid_BUILD_INCLUDE_DIRS}>")

ecm_generate_export_header(KF6Solid
    BASE_NAME Solid
    GROUP_BASE_NAME KF
    VERSION ${KF_VERSION}
    USE_VERSION_HEADER
    DEPRECATED_BASE_VERSION 0
    DEPRECATION_VERSIONS
    EXCLUDE_DEPRECATED_BEFORE_AND_AT ${EXCLUDE_DEPRECATED_BEFORE_AND_AT}
)

add_library(KF6::Solid ALIAS KF6Solid)

# Apps must include <Solid/File> or <solid/file.h>
target_include_directories(KF6Solid INTERFACE "$<INSTALL_INTERFACE:${KDE_INSTALL_INCLUDEDIR_KF}/Solid>")

target_link_libraries(KF6Solid PUBLIC Qt6::Core PRIVATE ${solid_PRIVATE_LIBS})

set_target_properties(KF6Solid PROPERTIES  VERSION ${SOLID_VERSION}
                                           SOVERSION ${SOLID_SOVERSION}
                                           EXPORT_NAME Solid
                                           AUTOMOC OFF
)

ecm_generate_headers(Solid_CamelCase_HEADERS
  HEADER_NAMES
  Device
  DeviceNotifier
  DeviceInterface
  GenericInterface
  Processor
  Block
  StorageAccess
  StorageDrive
  OpticalDrive
  StorageVolume
  OpticalDisc
  Camera
  PortableMediaPlayer
  Battery
  Predicate
  NetworkShare
  SolidNamespace

  RELATIVE devices/frontend
  REQUIRED_HEADERS Solid_HEADERS
  PREFIX Solid
)

ecm_generate_qdoc(KF6Solid solid.qdocconf)

install(FILES ${Solid_CamelCase_HEADERS} DESTINATION ${KDE_INSTALL_INCLUDEDIR_KF}/Solid/Solid COMPONENT Devel)

install(TARGETS KF6Solid EXPORT KF6SolidTargets ${KF_INSTALL_TARGETS_DEFAULT_ARGS})

########### static lib for tests  ###############

if (BUILD_TESTING)
  add_library(KF6Solid_static STATIC $<TARGET_OBJECTS:KF6Solid_objects>)
  set_target_properties(KF6Solid_static PROPERTIES AUTOMOC OFF)
  target_link_libraries(KF6Solid_static PUBLIC Qt6::Core PRIVATE ${solid_PRIVATE_LIBS})
  if (WIN32)
    # The tests link the objects statically, so they declare the Solid symbols without dllimport.
    target_compile_definitions(KF6Solid_static INTERFACE SOLID_STATIC_DEFINE=1)
  endif()
  target_include_directories(KF6Solid_static PUBLIC "$<BUILD_INTERFACE:${solid_BUILD_INCLUDE_DIRS}>")
endif()

########### install files ###############

install(FILES
  ${CMAKE_CURRENT_BINARY_DIR}/solid_export.h
  ${Solid_HEADERS}
  DESTINATION ${KDE_INSTALL_INCLUDEDIR_KF}/Solid/solid COMPONENT Devel
)

ecm_add_installed_library_check(KF6Solid
    PACKAGE_NAME "KF6Solid"
    PACKAGE_TARGET_NAMESPACE "KF6::"
    QT_STRICT_MODE_LEVEL 6.12
)

ecm_installed_library_check_include_strings(KF6Solid
    HEADERS ${Solid_CamelCase_HEADERS}
    PREFIX Solid
)

# only defined if true
if (UDEV_FOUND)
    set(_udev_check_args TYPE BOOL VALUE ${UDev_FOUND})
else()
    set(_udev_check_args UNDEFINED)
endif()
ecm_installed_library_check_cmake_variable(KF6Solid
    NAME "Solid_HAVE_UDev"
    ${_udev_check_args}
)

ecm_installed_library_check_version_preprocessor_macros(KF6Solid
    PREFIX SOLID
)
