#[[
This source file is part of the AnyCodable open source project

Copyright (c) 2024 The AnyCodable project authors
Licensed under MIT License

See https://github.com/Flight-School/AnyCodable/blob/master/LICENSE.md for license information
#]]

add_library(AnyCodable
  AnyCodable.swift
  AnyDecodable.swift
  AnyEncodable.swift)

get_swift_host_os(_swift_os)
set_target_properties(AnyCodable PROPERTIES
  SOVERSION 0
  INTERFACE_INCLUDE_DIRECTORIES
    "$<BUILD_INTERFACE:${CMAKE_Swift_MODULE_DIRECTORY}>;$<INSTALL_INTERFACE:${CMAKE_INSTALL_LIBDIR}/swift/${_swift_os}>")

_install_target(AnyCodable)
set_property(GLOBAL APPEND PROPERTY ANY_CODABLE_EXPORTS AnyCodable)
