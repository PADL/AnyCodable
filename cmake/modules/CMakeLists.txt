#[[
This source file is part of the AnyCodable open source project

Copyright (c) 2024 The AnyCodable project authors
Licensed under MIT License

See https://github.com/Flight-School/AnyCodable/blob/master/LICENSE.md for license information
#]]

include(CMakePackageConfigHelpers)

set(ANY_CODABLE_EXPORTS_FILE
  ${CMAKE_CURRENT_BINARY_DIR}/AnyCodableExports.cmake)

configure_file(AnyCodableConfig.cmake.in
  ${CMAKE_CURRENT_BINARY_DIR}/AnyCodableConfig.cmake)

get_property(ANY_CODABLE_EXPORTS GLOBAL PROPERTY ANY_CODABLE_EXPORTS)
export(TARGETS ${ANY_CODABLE_EXPORTS}
  NAMESPACE AnyCodable::
  FILE ${ANY_CODABLE_EXPORTS_FILE}
  EXPORT_LINK_INTERFACE_LIBRARIES)

install(EXPORT AnyCodableTargets
  FILE AnyCodableTargets.cmake
  NAMESPACE AnyCodable::
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/AnyCodable)

configure_package_config_file(
  AnyCodableConfig.cmake.in
  ${CMAKE_CURRENT_BINARY_DIR}/install/AnyCodableConfig.cmake
  INSTALL_DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/AnyCodable)

install(FILES
  ${CMAKE_CURRENT_BINARY_DIR}/install/AnyCodableConfig.cmake
  DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/AnyCodable)
