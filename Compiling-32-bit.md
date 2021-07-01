### 1. Add crutches
```diff
diff --git a/BUILD/compile-pentium32-debug b/BUILD/compile-pentium32-debug
index 3f5e7b50c53..0c1a9f1f49c 100755
--- a/BUILD/compile-pentium32-debug
+++ b/BUILD/compile-pentium32-debug
@@ -18,7 +18,8 @@
 path=`dirname $0`
 . "$path/SETUP.sh"

-extra_flags="$pentium_cflags $debug_cflags"
+lib_flags="-L/lib/i386-linux-gnu/ -L/usr/lib/i386-linux-gnu -L/usr/lib32 -L/lib32"
+extra_flags="$pentium_cflags $debug_cflags $lib_flags"
 extra_configs="$pentium_configs $debug_configs $disable_64_bit_plugins"

 . "$path/FINISH.sh"
diff --git a/CMakeLists.txt b/CMakeLists.txt
index d6cf989711d..fc2a7181fef 100644
--- a/CMakeLists.txt
+++ b/CMakeLists.txt
@@ -16,6 +16,9 @@

 CMAKE_MINIMUM_REQUIRED(VERSION 2.8.12)

+LINK_DIRECTORIES(/lib/i386-linux-gnu/ /usr/lib/i386-linux-gnu /usr/lib32 /lib /usr/lib)
+SET(CMAKE_LIBRARY_ARCHITECTURE i386-linux-gnu)
+
 IF(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
   # Setting build type to RelWithDebInfo as none was specified.
   # Must occur before PROJECT
diff --git a/cmake/configure.pl b/cmake/configure.pl
index 4085110b6fa..002c47cf3e7 100644
--- a/cmake/configure.pl
+++ b/cmake/configure.pl
@@ -19,7 +19,7 @@ use strict;
 use Cwd 'abs_path';
 use File::Basename;

-my $cmakeargs = "";
+my $cmakeargs = "-DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_LIBRARY_ARCHITECTURE=i386-linux-gnu";

 # Find source root directory
 # Assume this script is in <srcroot>/cmake
diff --git a/cmake/ssl.cmake b/cmake/ssl.cmake
index 5f54d77752c..9552cbe2ac0 100644
--- a/cmake/ssl.cmake
+++ b/cmake/ssl.cmake
@@ -116,7 +116,7 @@ MACRO (MYSQL_CHECK_SSL)
         SET(OPENSSL_ROOT_DIR ${WITH_SSL_PATH})
       ENDIF()
     ENDIF()
-    FIND_PACKAGE(OpenSSL)
+    FIND_PACKAGE(OpenSSL NO_DEFAULT_PATH)
     IF(OPENSSL_FOUND)
       SET(OPENSSL_LIBRARY ${OPENSSL_SSL_LIBRARY})
       INCLUDE(CheckSymbolExists)
```
### 2. Install packages
```
libssl-dev:i386 \
libssl1.1:i386 \
libpam0g:i386 \
libpam0g-dev:i386 \
libxml2-dev:i386 \
libxml2:i386
```
### 3. Run
```
./BUILD/compile-pentium32-debug
```
After it fails
### 4. Replace
`x86_64-linux-gnu` with `i386-linux-gnu` in `CMakeCache.txt` and
### 5. Run
```
make -j10
```