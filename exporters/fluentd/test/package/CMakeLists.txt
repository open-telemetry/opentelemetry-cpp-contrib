# Copyright The OpenTelemetry Authors
# SPDX-License-Identifier: Apache-2.0

cmake_minimum_required(VERSION 3.19)
project(fluentd_package_test LANGUAGES CXX)

file(READ "${CMAKE_CURRENT_LIST_DIR}/../../vcpkg.json" manifest)
string(JSON fluentd_version GET "${manifest}" version-semver)
find_package(opentelemetry-cpp-fluentd ${fluentd_version} EXACT CONFIG REQUIRED)
