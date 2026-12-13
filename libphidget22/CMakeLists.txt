cmake_minimum_required(VERSION 3.8)
project(libphidget22)

find_package(ament_cmake REQUIRED)

if(APPLE)
  # The Linux source tarball has no macOS platform layer. Phidgets publish macOS builds only
  # as an installer image (BSD-licensed, like the source): take Phidget22.framework out of it
  # without installing anything, and ship its universal binary as libphidget22.dylib.
  # Phidgets only publish this image under an unversioned "latest" URL, so a new upstream
  # release changes the hash: update PHIDGET22_MACOS_SHA256 (and the version note) then.
  # Version in this image: Phidget22 1.27 (built 2026-11-12).
  set(PHIDGET22_MACOS_URL "https://www.phidgets.com/downloads/phidget22/libraries/macos/Phidget22.dmg")
  set(PHIDGET22_MACOS_SHA256 "43a0f03fb7deaf9eb3ddfdf1c796d4ca7098b8b511150cbf68db6b199640f38a")
  set(_dmg "${CMAKE_CURRENT_BINARY_DIR}/Phidget22.dmg")
  set(_mnt "${CMAKE_CURRENT_BINARY_DIR}/phidget22_dmg")
  set(_pkg "${CMAKE_CURRENT_BINARY_DIR}/phidget22_pkg")
  set(_fw "${_pkg}/Phidget22Framework.pkg/Payload/Library/Frameworks/Phidget22.framework/Versions/A")
  set(_out "${CMAKE_CURRENT_BINARY_DIR}/libphidget22_install")
  if(NOT EXISTS "${_out}/lib/libphidget22.dylib")
    file(DOWNLOAD "${PHIDGET22_MACOS_URL}" "${_dmg}"
      EXPECTED_HASH SHA256=${PHIDGET22_MACOS_SHA256} TLS_VERIFY ON)
    file(REMOVE_RECURSE "${_mnt}" "${_pkg}")
    execute_process(COMMAND hdiutil attach -nobrowse -readonly -mountpoint "${_mnt}" "${_dmg}"
      OUTPUT_QUIET COMMAND_ERROR_IS_FATAL ANY)
    execute_process(COMMAND pkgutil --expand-full "${_mnt}/Phidgets.pkg" "${_pkg}"
      OUTPUT_QUIET RESULT_VARIABLE _expand_rc)
    execute_process(COMMAND hdiutil detach "${_mnt}" -quiet)
    if(NOT _expand_rc EQUAL 0 OR NOT EXISTS "${_fw}/Phidget22")
      message(FATAL_ERROR "Could not extract Phidget22.framework from ${_dmg}")
    endif()
    file(MAKE_DIRECTORY "${_out}/lib" "${_out}/include")
    file(COPY_FILE "${_fw}/Phidget22" "${_out}/lib/libphidget22.dylib")
    execute_process(COMMAND install_name_tool -id "@rpath/libphidget22.dylib"
      "${_out}/lib/libphidget22.dylib" COMMAND_ERROR_IS_FATAL ANY)
    # install_name_tool invalidates the signature; arm64 refuses to load unsigned code.
    execute_process(COMMAND codesign --force --sign - "${_out}/lib/libphidget22.dylib"
      OUTPUT_QUIET ERROR_QUIET COMMAND_ERROR_IS_FATAL ANY)
    file(COPY "${_fw}/Headers/" DESTINATION "${_out}/include")
  endif()
  # Into the prefix's lib/, which every ROS library already reaches via @rpath, so no
  # DYLD_LIBRARY_PATH hook is needed.
  install(FILES "${_out}/lib/libphidget22.dylib" DESTINATION ${CMAKE_INSTALL_PREFIX}/lib/)
  install(DIRECTORY "${_out}/include/"
    DESTINATION ${CMAKE_INSTALL_PREFIX}/opt/libphidget22/include/libphidget22/)
  set(PHIDGET22_LIB_RELPATH "lib/libphidget22.dylib")
else()
  set(extra_c_flags "-g -O2 -Wno-incompatible-pointer-types -Wno-deprecated-declarations -Wno-format-truncation -fPIC")

  include(ExternalProject)
  ExternalProject_Add(EP_${PROJECT_NAME}
      URL https://www.phidgets.com/downloads/phidget22/libraries/linux/libphidget22/libphidget22-1.19.20240304.tar.gz
      URL_MD5 9b059eaef8cb8ce70b8abd7e4d309d1d
      DOWNLOAD_EXTRACT_TIMESTAMP TRUE

      SOURCE_DIR ${PROJECT_BINARY_DIR}/${PROJECT_NAME}-src
      CONFIGURE_COMMAND
        <SOURCE_DIR>/configure
        CFLAGS=${extra_c_flags}
        --prefix=${CMAKE_CURRENT_BINARY_DIR}/libphidget22_install
        --disable-ldconfig
      BUILD_COMMAND $(MAKE)
      INSTALL_COMMAND $(MAKE) install
  )

  # The external project will install to the build folder, but we'll install that on make install.
  # Note that we install lib and include separately so we can add the extra level of indirection
  # to the include directory.
  install(
    DIRECTORY
      ${CMAKE_CURRENT_BINARY_DIR}/libphidget22_install/lib/
    DESTINATION
      ${CMAKE_INSTALL_PREFIX}/opt/libphidget22/lib/
  )

  install(
    DIRECTORY
      ${CMAKE_CURRENT_BINARY_DIR}/libphidget22_install/include/
    DESTINATION
      ${CMAKE_INSTALL_PREFIX}/opt/libphidget22/include/libphidget22/
  )

  ament_environment_hooks(env_hook/libphidget22_library_path.sh)
  set(ENV_VAR_NAME "LD_LIBRARY_PATH")
  set(ENV_VAR_VALUE "opt/libphidget22/lib")
  ament_environment_hooks(env_hook/libphidget22_library_path.dsv.in)
  set(PHIDGET22_LIB_RELPATH "opt/libphidget22/lib/libphidget22.so")
endif()

ament_package(CONFIG_EXTRAS "cmake/libphidget22-extras.cmake.in")
