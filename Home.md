# Building Couchbase

The instructions provided below specify the steps to build Couchbase version 6.0.0 on IBM z Systems for following distributions:

* Ubuntu (16.04, 18.04), RHEL (7.4, 7.5, 7.6), SLES (12 SP4), SLES (15)

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

#### Step 10: Set up the SOURCE_ROOT environment variable
```bash
	export SOURCE_ROOT=/<source_root>/
```

#### Step 1 : Install the Dependencies


*   Ubuntu (16.04) Only
```bash
	sudo apt-get update && sudo apt-get install autoconf automake check cmake curl flex gcc-5 git g++-5 libcurl4-openssl-dev libevent-dev libglib2.0-dev libncurses5-dev libsnappy-dev libssl-dev libtool libxml2-utils make openssl pkg-config python python-dev ruby sqlite3 subversion tar unixodbc unixodbc-dev vim wget xsltproc golang-1.10 xinetd
	sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 40
	sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-5 40
	export PATH=/usr/lib/go-1.10/bin:$PATH
```

*   Ubuntu (18.04) Only
```bash
	sudo apt-get update && sudo apt-get install autoconf automake check cmake curl flex gcc-5 git g++-5 libcurl4-gnutls-dev libevent-dev libglib2.0-dev libncurses5-dev libsnappy-dev libssl1.0-dev libtool libxml2-utils make openssl pkg-config python python-dev ruby sqlite3 subversion tar unixodbc unixodbc-dev vim wget xsltproc golang-1.10 xinetd
	sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 40
	sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-5 40
	export PATH=/usr/lib/go-1.10/bin:$PATH
```

*	RHEL (7.4, 7.5, 7.6) Only

```bash
		sudo yum install autoconf automake bzip2 bzip2-devel check check-devel cmake curl flex git java-1.8.0-ibm java-1.8.0-ibm-devel libcurl-devel libevent-devel libtool libxml2-devel libxslt-devel make ncurses-devel pkgconfig snappy-devel sqlite-devel subversion tar unixODBC unixODBC-devel vim wget xinetd golang gcc gcc-c++
```

*	SLES (12 SP4) Only

```bash
		sudo zypper install autoconf automake cmake curl flex git-core java-1.8.0-ibm java-1.8.0-ibm-devel libcurl-devel libevent-devel libtool libxml2-devel libxslt-devel make ncurses-devel pkg-config snappy-devel sqlite-devel subversion tar unixODBC unixODBC-devel vim wget xinetd gcc gcc-c++


In the following, if asked, choose to trust the key temporarily
					
		sudo zypper addrepo https://download.opensuse.org/repositories/devel:languages:go/SLE_12_SP3/devel:languages:go.repo
		sudo zypper install go
```

*	SLES (15) Only

```bash
		sudo zypper install autoconf automake cmake curl flex git-core libcurl-devel libevent-devel libtool libxml2-devel libxslt-devel make ncurses-devel pkg-config snappy-devel sqlite-devel subversion tar unixODBC unixODBC-devel vim wget gcc gcc-c++
		
In the following, if asked, choose to trust the key temporarily
			
		sudo zypper addrepo https://download.opensuse.org/repositories/devel:languages:go/SLE_15/devel:languages:go.repo
		sudo zypper install go
```

*	All platforms
		_**Note:** `python -V` should show `2.7._` 

*	For RHEL (7.4, 7.5, 7.6) and SLES 12 SP4 and SLES 15 only, install following additional dependency:

			* **gcc**(5.5.0)

```bash
	cd $SOURCE_ROOT
	wget http://ftp.gnu.org/gnu/gcc/gcc-5.5.0/gcc-5.5.0.tar.gz
	tar -xzf gcc-5.5.0.tar.gz && cd gcc-5.5.0
	./contrib/download_prerequisites
	mkdir build && cd build/
	../configure --disable-multilib --disable-checking --enable-languages=c,c++ --enable-multiarch --enable-shared --enable-threads=posix --without-included-gettext --with-system-zlib --prefix=/usr/local
	make && sudo make install
	mv /usr/bin/gcc /usr/bin/gcc-4.8.5
	mv /usr/bin/g++ /usr/bin/g++-4.8.5
	mv /usr/bin/c++ /usr/bin/c++-4.8.5
	rm /usr/bin/cc
	sudo update-alternatives --install /usr/bin/cc cc /usr/local/bin/gcc 40
	sudo update-alternatives --install /usr/bin/gcc gcc /usr/local/bin/gcc 40
	sudo update-alternatives --install /usr/bin/g++ g++ /usr/local/bin/g++ 40
	sudo update-alternatives --install /usr/bin/c++ c++ /usr/local/bin/c++ 40
	export CC=/usr/local/bin/s390x-ibm-linux-gnu-gcc
	export CXX=/usr/local/bin/s390x-ibm-linux-gnu-g++
	export LD_LIBRARY_PATH=/usr/local/lib64/:/usr/local/lib/:$LD_LIBRARY_PATH
	sudo /sbin/ldconfig
	gcc --version
```
		_**Note:** `gcc --version should show `5.5.0`._
		
*	Build openssl (Ubuntu 18.04 RHEL (7.4, 7.5, 7.6), and SLES 15 only)

```bash
  cd $SOURCE_ROOT
  wget https://ftp.openssl.org/source/old/1.0.2/openssl-1.0.2h.tar.gz
  tar zxf openssl-1.0.2h.tar.gz
  cd openssl-1.0.2h
  ./config --prefix=/usr --openssldir=/etc/ssl --libdir=lib shared zlib-dynamic
  make && sudo make install
```		

*	For SLES 15 only

```bash
  ln -s /usr/lib/libcrypto.so.1.0.0 /usr/lib64/libcrypto.so
  ln -s /usr/lib/libssl.so.1.0.0 /usr/lib64/libssl.so
```

*	Update cmake (RHEL 7.4, 7.5, 7.6 Only)

```bash
  cd $SOURCE_ROOT
  wget https://github.com/Kitware/CMake/releases/download/v3.14.5/cmake-3.14.5.tar.gz
  tar -xvf cmake-3.14.5.tar.gz
  cd cmake-3.14.5
  ./bootstrap
  make && sudo make install
```bash


*   Install Java (Ubuntu 16.04, 18.04 and SLES 15 Only)

		Download the Java SDK 8 Installable package for Linux on z Systems 64-bit from [here](https://developer.ibm.com/javasdk/downloads/#tab_sdk8) and use the command below to install java  
```bash
  cd $SOURCE_ROOT
  chmod +x ibm-java-s390x-sdk-8.0-5.30.bin
  sudo ./ibm-java-s390x-sdk-8.0-5./30.bin
  export JAVA_HOME=<path_to_java_installation_directory>
  export PATH=$JAVA_HOME/bin:$PATH
```
                _**Note:** `java -version` should show `1.8.0_191`._



**Other dependencies**




*	To install json, follow the steps given below:
```bash
	cd $SOURCE_ROOT
	git clone https://github.com/nlohmann/json
	cd json
	export PATH=$PATH:`pwd`
```

  *	To install Boost 1.69.0 follow the steps given below:
```bash
	cd $SOURCE_ROOT
	wget https://dl.bintray.com/boostorg/release/1.69.0/source/boost_1_69_0.tar.gz
	tar -xvzf boost_1_69_0.tar.gz
	sudo ln -s $SOURCE_ROOT/boost_1_69_0/boost /usr/include/boost
```

*	To install Erlang couchbase-watson, follow the steps given below:

```bash
	cd $SOURCE_ROOT
	git clone https://github.com/couchbasedeps/erlang.git
	cd erlang && git checkout couchbase-watson
	./otp_build autoconf
	touch lib/debugger/SKIP lib/megaco/SKIP lib/observer/SKIP lib/wx/SKIP
```

* For (Ubuntu 16.04, RHEL, and SLES Only)
```bash
	./configure --prefix=/usr/local --enable-smp-support --disable-hipe --disable-fp-exceptions CFLAGS="-fno-strict-aliasing -O3 -ggdb3 -DOPENSSL_NO_EC=1"
	make -j$(cat /proc/cpuinfo | grep processor | wc -l) && sudo make install
```


* For (Ubuntu 18.04 Only)

```bash
	./configure --prefix=/usr/local --enable-smp-support --disable-hipe --disable-fp-exceptions CFLAGS="-fno-strict-aliasing -O3 -ggdb3"
	make -j$(cat /proc/cpuinfo | grep processor | wc -l) && sudo make install
```

*	To install Flatbuffers, follow the steps given below:

	* Download the source code

```bash
	cd $SOURCE_ROOT
	git clone https://github.com/google/flatbuffers
	cd flatbuffers && git checkout v1.5.0
```

	* Edit the file `include/flatbuffers/flatbuffers.h`

```diff
@@ -69,6 +69,7 @@

 // The wire format uses a little endian encoding (since that's efficient for
 // the common platforms).
+#define FLATBUFFERS_LITTLEENDIAN 0
 #if !defined(FLATBUFFERS_LITTLEENDIAN)
 	#if defined(__GNUC__) || defined(__clang__)
 #ifdef __BIG_ENDIAN__
```

	* Install Flatbuffers

```bash
	cmake -G "Unix Makefiles"
	make && export PATH=$PATH:`pwd`
	sudo make install
```

*	To install ICU 54.1, follow the steps given below:

```bash
	cd $SOURCE_ROOT
	git clone https://github.com/couchbasedeps/icu4c.git
	cd icu4c/source && git checkout r54.1
	./configure --prefix=/usr/local --disable-extras --disable-layout --disable-tests --disable-samples
	make && sudo make install
```


*	To install Jemalloc 4.3.1, follow the steps given below:

```bash
	cd $SOURCE_ROOT
	git clone https://github.com/couchbasedeps/jemalloc.git
	cd jemalloc && git checkout 4.3.1
	autoconf configure.ac > configure
	chmod u+x configure
	CPPFLAGS=-I/usr/local/include ./configure --prefix=/usr/local --with-jemalloc-prefix=je_ --disable-cache-oblivious --disable-zone-allocator --enable-prof
	make build_lib_shared
	sudo make install_lib_shared install_include
```

*	To install V8 5.9-couchbase libraries, follow the steps given below:

```bash
	cd $SOURCE_ROOT
	git clone https://github.com/couchbasedeps/v8.git
	cd v8
	git checkout 5.9-couchbase
	make -j$(cat /proc/cpuinfo | grep processor | wc -l) s390x.release GYPFLAGS+="-Dcomponent=shared_library -Dv8_enable_backtrace=1 -Dv8_use_snapshot='true' -Dclang=0 -Dv8_use_external_startup_data=0 -Dv8_enable_i18n_support=0 -Dtest_isolation_mode=noop" PYTHONPATH=`pwd`/third_party/argparse-1.4.0
	sudo cp -vR include/* /usr/local/include/
	sudo chmod 644 /usr/local/include/libplatform/libplatform.h
	sudo chmod 644 /usr/local/include/v8*h
	sudo cp -v out/s390x.release/lib.target/libv8*.so /usr/local/lib/
	sudo chmod -f 755 /usr/local/lib/libv8*.so
```



#### Step 2 : Download the Repo tool

*	Download the Repo tool using cURL tool and ensure that it has execute permissions

```bash
	cd $SOURCE_ROOT
	curl https://storage.googleapis.com/git-repo-downloads/repo > repo
	chmod a+x repo
```

#### Step 3 : Build, install and test Couchbase

*	Create a directory couchbase

```bash
	mkdir -p $SOURCE_ROOT/couchbase
```

*	Clone the Couchbase 6.0.0 release using the the manifest file via Repo tool with the _init_ and _sync_ commands

```bash
	cd $SOURCE_ROOT/couchbase
	git config --global user.email your@email.addr
	git config --global user.name  your_name
	../repo init -u git://github.com/couchbase/manifest -m released/6.0.0.xml
	../repo sync
```

*	Edit the following files

1. `$SOURCE_ROOT/couchbase/tlm/CMakeLists.txt`

```diff
@@ -73,7 +73,7 @@

 # Try to download the prebuilt 3rd-party dependencies by default
 IF (NOT DEFINED CB_DOWNLOAD_DEPS)
-   SET(CB_DOWNLOAD_DEPS True
+   SET(CB_DOWNLOAD_DEPS False
        CACHE BOOL "Download prebuilt dependencies by default")
 ENDIF (NOT DEFINED CB_DOWNLOAD_DEPS)

@@ -120,7 +120,7 @@
 INCLUDE(FindCouchbaseErlang)
 INCLUDE(FindCouchbaseDtrace)
 INCLUDE(FindCouchbaseGo)
-INCLUDE(FindCouchbaseBreakpad)
+#INCLUDE(FindCouchbaseBreakpad)
 INCLUDE(FindCouchbaseFlatbuffers)
 INCLUDE(FindCouchbaseValgrind)
 INCLUDE(FindCouchbaseV8)
```

2. `$SOURCE_ROOT/couchbase/forestdb/src/arch.h`

```diff
@@ -330,6 +330,10 @@
         #define spin_unlock(arg) pthread_spin_unlock(arg)
         #define spin_destroy(arg) pthread_spin_destroy(arg)
         #define SPIN_INITIALIZER (spin_t)(1)
+        #if defined(__s390x__)
+            #undef SPIN_INITIALIZER
+            #define SPIN_INITIALIZER (spin_t)(0)
+        #endif
     #endif
     #ifndef mutex_t
         // mutex
```

3. `$SOURCE_ROOT/couchbase/couchstore/src/views/bin/couch_view_file_merger.cc`

```diff
@@ -37,8 +37,7 @@
     MERGE_FILE_TYPE_ID_BTREE = 'i',
     MERGE_FILE_TYPE_MAPREDUCE_VIEW = 'v',
     MERGE_FILE_TYPE_SPATIAL = 's'
-} merge_file_type_t;
-
+}; typedef unsigned char merge_file_type_t;

 int main(int argc, char *argv[])
 {
```

4. `$SOURCE_ROOT/couchbase/forestdb/utils/debug.cc`

```diff
@@ -89,6 +89,8 @@
  ucontext_t *u = (ucontext_t *)context;
 #ifdef REG_RIP // Test if the Program Counter is 64 bits
  unsigned char *pc = (unsigned char *)u->uc_mcontext.gregs[REG_RIP];
+#elif __s390x__
+    unsigned char *pc = (unsigned char *)u->uc_mcontext.psw.addr;
 #else // 32 bit machine, PC is stored in %eip register
  unsigned char *pc = (unsigned char *)u->uc_mcontext.gregs[REG_EIP];
 #endif // REG_RIP for 64-bit machines
```

5. `$SOURCE_ROOT/couchbase/platform/CMakeLists.txt`

```diff
@@ -187,7 +187,6 @@
 src/cbassert.c
 src/checked_snprintf.cc
 src/crc32c.cc
-src/crc32c_sse4_2.cc
 src/crc32c_private.h
 src/getopt.cc
 src/global_new_replacement.cc
```

6. `$SOURCE_ROOT/couchbase/platform/include/platform/crc32c.h`

```diff
@@ -39,7 +39,7 @@
 // To fix will require refactoring to hide the X86 dependencies when
 // built on another platform.
 //
-#if !defined(__x86_64__) && !defined(_M_X64) && !defined(_M_IX86)
+#if !defined(__x86_64__) && !defined(_M_X64) && !defined(_M_IX86) && !defined(__s390x__)
 #error "crc32c requires X86 SSE4.2 for hardware acceleration"
 #endif
```

7. `$SOURCE_ROOT/couchbase/platform/src/crc32c.cc `

```diff
@@ -52,6 +52,7 @@
 //

 #include "platform/crc32c.h"
+#include <crc32-s390x.h>
 #include "crc32c_private.h"

 #include <stdint.h>
@@ -60,7 +61,7 @@
 // select header file for cpuid.
 #if defined(WIN32)
 #include <intrin.h>
-#elif defined(__clang__) || defined(__GNUC__)
+#elif defined(__clang__) || defined(__GNUC__) && !defined(__s390x__)
 #include <cpuid.h>
 #endif

@@ -368,10 +369,10 @@ extern uint32_t crc32c_hw(const uint8_t* buf, size_t len, uint32_t crc_in);
 // If SSE4.2 is available then hardware acceleration is used.
 //
 crc32c_function setup_crc32c() {
-    const uint32_t SSE42 = 0x00100000;
+//    const uint32_t SSE42 = 0x00100000;

	 crc32c_function f = crc32c_sw;
-
+/*
 #if defined(WIN32)
	 std::array<int, 4> registers = {{0,0,0,0}};
	 __cpuid(registers.data(), 1);
@@ -383,7 +384,7 @@ crc32c_function setup_crc32c() {
	 if (registers[2] & SSE42) {
		 f = crc32c_hw;
	 }
-
+*/
	 return f;
 }
```

8. `$SOURCE_ROOT/couchbase/platform/tests/CMakeLists.txt`

```diff
@@ -5,7 +5,7 @@
ADD_SUBDIRECTORY(checked_snprintf)
ADD_SUBDIRECTORY(cjson)
ADD_SUBDIRECTORY(corestore)
-ADD_SUBDIRECTORY(crc32)
+#ADD_SUBDIRECTORY(crc32)
ADD_SUBDIRECTORY(dirutils)
ADD_SUBDIRECTORY(gethrtime)
ADD_SUBDIRECTORY(gettimeofday)
```

9. `$SOURCE_ROOT/couchbase/goproj/src/github.com/couchbase/indexing/secondary/memdb/skiplist/skiplist.go `

```diff
@@ -74,12 +74,13 @@ func NewWithConfig(cfg Config) *Skiplist {
		}

		if cfg.UseMemoryMgmt {
-               s.freeNode = func(n *Node) {
-                       if Debug {
-                               debugMarkFree(n)
-                       }
-                       cfg.Free(unsafe.Pointer(n))
-               }
+                s.freeNode = func(*Node) {}
+       //      s.freeNode = func(n *Node) {
+       //              if Debug {
+       //                      debugMarkFree(n)
+       //              }
+       //              cfg.Free(unsafe.Pointer(n))
+       //      }
		} else {
				s.freeNode = func(*Node) {}
		}
```

10. `$SOURCE_ROOT/couchbase/kv_engine/daemon/subdocument_validators.cc`

```diff
@@ -435,7 +435,7 @@

if ((req->request.magic != PROTOCOL_BINARY_REQ) ||
     (req->request.keylen == 0) ||
- (req->request.bodylen < minimum_body_len) ||
+	(htonl(__bswap_32(req->request.bodylen)) < minimum_body_len) ||
    (req->request.datatype != PROTOCOL_BINARY_RAW_BYTES)) {
      return PROTOCOL_BINARY_RESPONSE_EINVAL;
    }
```

11.	`$SOURCE_ROOT/couchbase/benchmark/src/cycleclock.h`

```diff
@@ -82,6 +82,11 @@
   uint64_t low, high;
   __asm__ volatile("rdtsc" : "=a"(low), "=d"(high));
   return (high << 32) | low;
+#elif defined(__s390__) // Covers both s390 and s390x.
+  // Return the CPU clock.
+  uint64_t tsc;
+  asm("stck %0" : "=Q"(tsc) : : "cc");
+  return tsc;
 #elif defined(__powerpc__) || defined(__ppc__)
   // This returns a time-base, which is not always precisely a cycle-count.
   int64_t tbl, tbu0, tbu1;
```

12. `$SOURCE_ROOT/couchbase/platform/include/platform/cacheline_padded.h`

```diff
@@ -20,7 +20,7 @@
 // expect this to be a single cache line (64B on x86-64), but on
 // Sandybridge (at least) it has been observed that pairs of
 // cachelines can interfere with each other.
-#define FALSE_SHARING_RANGE 128
+#define FALSE_SHARING_RANGE 64

 namespace cb {
```

13. `$SOURCE_ROOT/couchbase/kv_engine/engines/ep/src/ep_engine.cc`

```diff
@@ -4353,7 +4353,7 @@
             vb_id);

         // Get key stats
-        uint16_t keystatus = 0;
+        uint8_t keystatus = 0;
         struct key_stats kstats;
         memset(&kstats, 0, sizeof(key_stats));
         ENGINE_ERROR_CODE rv = kvBucket->getKeyStats(
```

14. `$SOURCE_ROOT/couchbase/tlm/cmake/Modules/FindCouchbaseNlohmannJson.cmake`
  In the following, substitute the actual directory for <source_root>
```diff
@@ -3,7 +3,7 @@
 #
 #  NLOHMANN_JSON_INCLUDE_DIR

-SET(_nhlomann_json_exploded ${CMAKE_BINARY_DIR}/tlm/deps/json.exploded)
+SET(_nhlomann_json_exploded <source_root>/json/)
```

15. `$SOURCE_ROOT/couchbase/kv_engine/engines/ep/src/tagged_ptr.h`

```diff
@@ -19,7 +19,7 @@

 #include <memory>

-#if !__x86_64__ && !_M_X64
+#if !__x86_64__ && !_M_X64 && !__s390x__
 #error "TaggedPtr is x64 specific code.  Not tested on other architectures"
 #endif
 ```

16. `$SOURCE_ROOT/couchbase/tlm/cmake/Modules/CBDownloadDeps.cmake`

```diff
@@ -269,11 +269,7 @@
       SET (_gofile "go${GOVERSION}.freebsd-amd64.tar.gz")
    ELSE ()
       # Presumed Linux
-      SET (_gofile "go${GOVERSION}.linux-amd64.tar.gz")
+      IF  (_arch STREQUAL "s390x")
+         SET (_gofile "go${GOVERSION}.linux-s390x.tar.gz")
+      ELSE ()
+         SET (_gofile "go${GOVERSION}.linux-amd64.tar.gz")
+      ENDIF ()
    SET (_cachefile "${CB_DOWNLOAD_DEPS_CACHE}/${_gofile}")
    IF (NOT EXISTS "${_cachefile}")
```

17. `$SOURCE_ROOT/couchbase/kv_engine/engines/ep/tests/ep_testsuite_xdcr.cc`
```diff
@@ -2384,7 +2384,7 @@
     itemMeta.flags = 0xdeadbeef;

     // Watson (4.6) accepts valid encodings, but ignores them
-    std::vector<char> junkMeta = {-2,-1,2,3};
+    std::vector<char> junkMeta = {char(-2),char(-1),2,3};

     int force = 0;
```

18. `$SOURCE_ROOT/couchbase/platform/include/platform/n_byte_integer.h`
```diff
@@ -98,12 +98,20 @@
     /// @return the current value as a uint64_t
     uint64_t load() const {
         uint64_t value = 0;
+#if __s390x__
+	std::copy_n(counter.begin(), N, ((8-N)+reinterpret_cast<uint8_t*>(&value)));
+#else
         std::copy_n(counter.begin(), N, reinterpret_cast<uint8_t*>(&value));
+#endif
         return value;
     }
 
     void store(uint64_t value) {
+#if __s390x__
+        std::copy_n((reinterpret_cast<uint8_t*>(&value)+(8-N)), N, counter.begin());
+#else
         std::copy_n(reinterpret_cast<uint8_t*>(&value), N, counter.begin());
+#endif
     }
 
     /// The current value of the n-byte integer
```

*	Edit the following file for Ubuntu 16.04 and 18.04 only
1. `$SOURCE_ROOT/couchbase/tlm/cmake/Modules/FindCouchbaseLibevent.cmake`
```diff
@@ -45,8 +44,11 @@ macro(get_directory _dirname filename)
			 get_filename_component(${_dirname} ${resolved} DIRECTORY)
		   endif ()
		 endmacro(get_directory _dirname filename)
-
+set(LIBEVENT_INCLUDE_DIR /usr/include)
+set(LIBEVENT_EXTRA_LIB /usr/lib/s390x-linux-gnu/libevent_extra.so)
+set(LIBEVENT_CORE_LIB /usr/lib/s390x-linux-gnu/libevent_core.so)
+set(LIBEVENT_THREAD_LIB /usr/lib/s390x-linux-gnu/libevent_pthreads.so)
 set(_libevent_exploded ${CMAKE_BINARY_DIR}/tlm/deps/libevent.exploded)
```

*	Replace Boltdb package

```bash
	cd $SOURCE_ROOT/couchbase/godeps/src/github.com/
	mv boltdb boltdb_ORIG
	mkdir boltdb
	cd boltdb
	git clone https://github.com/boltdb/bolt.git
	cd bolt/
	git checkout v1.3.0
```

*	Add the  s390x crc32 support to the source code.

```bash
	cd $SOURCE_ROOT
	git clone https://github.com/linux-on-ibm-z/crc32-s390x.git
	cd crc32-s390x
	export CC=/usr/bin/gcc
```

*	Change the following file (SLES 12 SP4, SLES 15, RHEL only)

`$SOURCE_ROOT/crc32-s390x/Makefile`


```diff
@@ -1,4 +1,4 @@
-CFLAGS=-Icrc32-vpmsum
+CFLAGS=-Icrc32-vpmsum -march=z13
 
 CRC32_POLY=0x04C11DB7
 CRC32C_POLY=0x1EDC6F41
@@ -22,10 +22,10 @@
 all: $(PROGS)
 
 crc32be-vx.o: crc32be-vx.S
-	$(CC) -c crc32be-vx.S
+	$(CC) -march=z13 -c crc32be-vx.S
 
 crc32le-vx.o: crc32le-vx.S
-	$(CC) -c crc32le-vx.S
+	$(CC) -march=z13 -c crc32le-vx.S


 libcrc32_s390x.a: crc32-s390x.o crc32be-vx.o crc32le-vx.o
 	ar rcs $@ $^ 
```

*	For all platforms

```bash
	make && sudo cp crc32-s390x.h /usr/local/include/
```

	* For RHEL

```
	sudo cp libcrc32_s390x.a /usr/local/lib64/
```

	* For Ubuntu

```
	sudo cp libcrc32_s390x.a /usr/local/lib/
```

	* For SLES

```
	sudo cp libcrc32_s390x.a /usr/local/lib/
	sudo cp libcrc32_s390x.a /usr/local/lib64/
```

*    Replace sys package

```bash
cd $SOURCE_ROOT/couchbase/godeps/src/golang.org/x/
mv sys sys_ORIG
git clone https://github.com/golang/sys.git
```

*	Set environment variable

```bash
	export CB_MULTI_GO=0
```

*	Set environment variable (SLES 15 only)

```bash
	export LD_LIBRARY_PATH=/usr/lib:/usr/local/lib:/usr/lib64:$LD_LIBRARY_PATH
```

*	Set environment variable (Ubuntu only)

```bash
	export LD_LIBRARY_PATH=/usr/local/lib64/:/usr/lib:/usr/lib64:/usr/local/lib/
	export LD_LIBRARY_PATH=$SOURCE_ROOT/couchbase/build/kv_engine:$LD_LIBRARY_PATH
```

*	Install go tool yacc

```bash
	export GOPATH=$HOME/go
	go get -u golang.org/x/tools/cmd/goyacc
```

	*  RHEL
	
```bash
	sudo ln -s $GOPATH/bin/goyacc /usr/lib/golang/pkg/tool/linux_s390x/
	sudo ln -sf /usr/lib/golang/pkg/tool/linux_s390x/goyacc /usr/lib/golang/pkg/tool/linux_s390x/yacc
	sudo chmod -f 755 /usr/lib/golang/pkg/tool/linux_s390x/goyacc
```
   *  Ubuntu
   
```bash
	sudo cp $HOME/go/bin/goyacc /usr/lib/go-1.10/pkg/tool/linux_s390x/
	sudo chown root:root /usr/lib/go-1.10/pkg/tool/linux_s390x/goyacc
	sudo chmod -f 755 /usr/lib/go-1.10/pkg/tool/linux_s390x/goyacc
	sudo ln -sf /usr/lib/go-1.10/pkg/tool/linux_s390x/goyacc /usr/lib/go-1.10/pkg/tool/linux_s390x/yacc
```

   *  SLES
   
```bash 
   sudo cp $HOME/go/bin/goyacc  /usr/lib64/go/1.11/pkg/tool/linux_s390x/
   sudo chown root:root  /usr/lib64/go/1.11/pkg/tool/linux_s390x/goyacc
   sudo chmod -f 755  /usr/lib64/go/1.11/pkg/tool/linux_s390x/goyacc
   sudo ln -sf /usr/lib64/go/1.11/pkg/tool/linux_s390x/goyacc /usr/lib64/go/1.11/pkg/tool/linux_s390x/yacc
```


*	Change the following files (SLES 15 only):

1. `$SOURCE_ROOT/couchbase/kv_engine/testsuite/breakdancer/engine_test.py`

```diff
@@ -185,7 +185,7 @@
     static engine_test_t tests[]  = {
 
 """ % fname)
-        for seq in sorted(seq):
+        for seq in seq:
             writer.write('        TEST_CASE("%s",\n         %s,\n         test_setup, teardown, NULL, NULL, NULL),\n' % (
                     ', '.join(a.name for a in seq),
                     self.testName(seq)))
```

2. `$SOURCE_ROOT/couchbase/kv_engine/testsuite/breakdancer/breakdancer.py`

```diff
@@ -90,7 +90,7 @@
                                                   duplicates))
     tests = set(itertools.permutations(instances, length))
     driver.preSuite(tests)
-    for seq in sorted(tests):
+    for seq in tests:
         state = driver.newState()
         driver.startSequence(seq)
         for a in seq:
```

*	Run the make command and start the building procedure

```bash
	cd $SOURCE_ROOT/couchbase/
	make
```		

*	Run the test cases using ctest tool

```bash
	cd $SOURCE_ROOT/couchbase/build/
	ctest
```    
	***Note**:
				As of publishing this recipe, the following errors occur exclusive to z.These are only problems
				with the written test cases, and do not indicate problems in couch-base itself.

     - memcached-timestamp-test: fails if the user is in a timezone other than EDT

	 - couchstore-testapp: Snappy compression creates a slightly smaller output on z in this case and though the compression is correct,
				                    the test case checks for the size specifically, and fails when it finds an unexpected value.

	- memcached_mcbp_test: The test case leaves garbage data inside of a variable, causing an error once the variable is used.


#### Step 5 : Start the server

*	Use the below command to start Couchbase Server

		$SOURCE_ROOT/couchbase/install/bin/couchbase-server -- -noinput &

	You can view the Couchbase UI at   `http://hostname:8091`           



##### References:
http://www.couchbase.com/nosql-databases/couchbase-server
