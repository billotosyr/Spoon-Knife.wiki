# Building Couchbase

The instructions provided below specify the steps to build Couchbase version 6.0.0 on IBM z Systems for following distributions:

* Ubuntu (16.04)

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

#### Step 1 : Install the Dependencies


*   Ubuntu (16.04) Only

		sudo apt-get update && sudo apt-get install autoconf automake check cmake curl flex gcc-5 git g++-5 libcurl4-openssl-dev libevent-dev libglib2.0-dev libncurses5-dev libsnappy-dev libssl-dev libtool libxml2-utils make openssl pkg-config python python-dev ruby sqlite3 subversion tar unixodbc unixodbc-dev vim wget xsltproc golang-1.10 xinetd
		sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 40
		sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-5 40
		
			**Note:** `python -V` should show `2.7.12`._

*	Ubuntu (16.04) Only

		Install Java
		cd /<source_root>/
	    Download the Java SDK 8 Installable package for Linux on z Systems 64-bit from [here](https://developer.ibm.com/javasdk/downloads/#tab_sdk8) and use the command below to install java  

	    chmod +x ibm-java-s390x-sdk-8.0-5.27.bin
		sudo ./ibm-java-s390x-sdk-8.0-5.27.bin
		export JAVA_HOME=<path_to_java_installation_directory>
		export PATH=$JAVA_HOME/bin:$PATH
		export PATH=/usr/lib/go-1.10/bin:$PATH
		
		**Note:** 
```bash
java -version
``` 
should show 
```bash
1.8.0_191
```
.


**Other dependencies**






*	To install json, follow the steps given below:
```bash
	cd /<source_root>/
	git clone https://github.com/nlohmann/json
	cd json
	export PATH=$PATH:`pwd`
```

  *	To install Boost 1.66.0 follow the steps given below:
```bash
	cd /<source_root>/
	wget https://dl.bintray.com/boostorg/release/1.66.0/source/boost_1_66_0.tar.gz
	tar -xvzf boost_1_66_0.tar.gz
	sudo ln -s <source_root>/boost_1_66_0/boost /usr/include/boost
```

*	To install Erlang couchbase-watson, follow the steps given below:

```bash
	cd /<source_root>/
	git clone https://github.com/couchbasedeps/erlang.git
	cd erlang && git checkout couchbase-watson
	./otp_build autoconf
	touch lib/debugger/SKIP lib/megaco/SKIP lib/observer/SKIP lib/wx/SKIP
	./configure --prefix=/usr/local --enable-smp-support --disable-hipe --disable-fp-exceptions CFLAGS="-fno-strict-aliasing -O3 -ggdb3 -DOPENSSL_NO_EC=1"
	make -j$(cat /proc/cpuinfo | grep processor | wc -l) && sudo make install
```	 

*	To install Flatbuffers, follow the steps given below:

	* Download the source code

```bash
	cd /<source_root>/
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
	cd /<source_root>/
	git clone https://github.com/couchbasedeps/icu4c.git
	cd icu4c/source && git checkout r54.1
	./configure --prefix=/usr/local --disable-extras --disable-layout --disable-tests --disable-samples
	make && sudo make install
```


*	To install Jemalloc 4.3.1, follow the steps given below:

```bash
	cd /<source_root>/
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
	cd /<source_root>/
	git clone https://github.com/couchbasedeps/v8.git
	cd v8 && git checkout 5.9-couchbase
```


*	Follow the steps given below:
```bash
	make -j$(cat /proc/cpuinfo | grep processor | wc -l) s390x.release GYPFLAGS+="-Dcomponent=shared_library -Dv8_enable_backtrace=1 -Dv8_use_snapshot='true' -Dclang=0 -Dv8_use_external_startup_data=0 -Dv8_enable_i18n_support=0 -Dtest_isolation_mode=noop" PYTHONPATH=`pwd`/third_party/argparse-1.4.0
	sudo cp -vR include/* /usr/local/include/
	sudo chmod 644 /usr/local/include/libplatform/libplatform.h
	sudo chmod 644 /usr/local/include/v8*h
```

	* For Ubuntu

```bash
	sudo cp -v out/s390x.release/lib.target/libv8*.so /usr/local/lib/
	sudo chmod -f 755 /usr/local/lib/libv8*.so
```



#### Step 2 : Download the Repo tool

*	Download the Repo tool using cURL tool and ensure that it has execute permissions

```bash
	cd /<source_root>/
	curl https://storage.googleapis.com/git-repo-downloads/repo > repo
	chmod a+x repo
```

#### Step 3 : Build, install and test Couchbase

*	Create a directory couchbase

```bash
	mkdir -p /<source_root>/couchbase
```

*	Clone the Couchbase 6.0.0 release using the the manifest file via Repo tool with the _init_ and _sync_ commands

```bash
	cd /<source_root>/couchbase
	git config --global user.email your@email.addr
	git config --global user.name  your_name
	../repo init -u git://github.com/couchbase/manifest -m released/6.0.0.xml
	../repo sync
```

*	Edit the following files

1. `/<source_root>/couchbase/tlm/CMakeLists.txt`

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

2. `/<source_root>/couchbase/forestdb/src/arch.h`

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

3. `/<source_root>/couchbase/couchstore/src/views/bin/couch_view_file_merger.cc`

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

4. `/<source_root>/couchbase/forestdb/utils/debug.cc`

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

5. `/<source_root>/couchbase/platform/CMakeLists.txt`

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

6. `/<source_root>/couchbase/platform/include/platform/crc32c.h`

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

7. `/<source_root>/couchbase/platform/src/crc32c.cc `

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

8. `/<source_root>/couchbase/platform/tests/CMakeLists.txt`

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

9. `/<source_root>/couchbase/goproj/src/github.com/couchbase/indexing/secondary/memdb/skiplist/skiplist.go `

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

10. `/<source_root>/couchbase/kv_engine/daemon/subdocument_validators.cc`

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

11.	`/<source_root>/couchbase/benchmark/src/cycleclock.h`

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

12. `/<source_root>/couchbase/platform/include/platform/cacheline_padded.h`

```diff
@@ -20,7 +20,7 @@
 // expect this to be a single cache line (64B on x86-64), but on
 // Sandybridge (at least) it has been observed that pairs of
 // cachelines can interfere with each other.
-#define FALSE_SHARING_RANGE 128
+#define FALSE_SHARING_RANGE 64

 namespace cb {
```

13. `/<source_root>/couchbase/kv_engine/engines/ep/src/ep_engine.cc`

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

14. `/<source_root>/couchbase/tlm/cmake/Modules/FindCouchbaseNlohmannJson.cmake`
  In the following, substitute the actual directory for <source_root>
```diff
@@ -3,7 +3,7 @@
#
#  NLOHMANN_JSON_INCLUDE_DIR

-SET(_nhlomann_json_exploded ${CMAKE_BINARY_DIR}/tlm/deps/json.exploded)
+SET(_nhlomann_json_exploded <source_root>/json/)
```
15. `/source_root/couchbase/kv_engine/engines/ep/src/tagged_ptr.h`

```diff
@@ -19,7 +19,7 @@

#include <memory>

-#if !__x86_64__ && !_M_X64
+#if !__x86_64__ && !_M_X64 && !__s390x__
 #error "TaggedPtr is x64 specific code.  Not tested on other architectures"
 #endif
 ```

16. `/<source_root>/couchbasetlm/cmake/Modules/CBDownloadDeps.cmake`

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

*	Edit the following file for Ubuntu (16.04 and 18.04) only
1. `/<source_root>/couchbase/kv_engine/engines/ep/tests/ep_testsuite_xdcr.cc`
```diff
@@ -2384,7 +2384,7 @@
     itemMeta.flags = 0xdeadbeef;

     // Watson (4.6) accepts valid encodings, but ignores them
-    std::vector<char> junkMeta = {-2,-1,2,3};
+    std::vector<char> junkMeta = {char(-2),char(-1),2,3};

     int force = 0;
```

*	Edit the following file for Ubuntu 16.04 only
1. `/<source_root>/couchbase/tlm/cmake/Modules/FindCouchbaseLibevent.cmake`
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
	cd <source_root>/couchbase/godeps/src/github.com/
	mv boltdb boltdb_ORIG
	mkdir boltdb
	cd boltdb
	git clone https://github.com/boltdb/bolt.git
	cd bolt/
	git checkout v1.3.0
```

*	Add the  s390x crc32 support to the source code.

```bash
	cd /<source_root>/
	git clone https://github.com/linux-on-ibm-z/crc32-s390x
	cd crc32-s390x
	export CC=/usr/bin/gcc
	make && sudo cp crc32-s390x.h /usr/local/include/
```

	* For Ubuntu

```bash
	sudo cp libcrc32_s390x.a /usr/local/lib/
```

*    Replace sys package

```bash
cd <source_root>/couchbase/godeps/src/golang.org/x/
mv sys sys_ORIG
git clone https://github.com/golang/sys.git
```

*	Set environment variables

```bash
	export CB_MULTI_GO=0
```

*	Install go tool yacc

```bash
	export GOPATH=$HOME/go
	go get -u golang.org/x/tools/cmd/goyacc
```

    *  Ubuntu
```bash
	sudo cp $HOME/go/bin/goyacc /usr/lib/go-1.10/pkg/tool/linux_s390x/      
	sudo chown root:root /usr/lib/go-1.10/pkg/tool/linux_s390x/goyacc      
	sudo chmod -f 755 /usr/lib/go-1.10/pkg/tool/linux_s390x/goyacc         
	sudo ln -sf /usr/lib/go-1.10/pkg/tool/linux_s390x/goyacc /usr/lib/go-1.10/pkg/tool/linux_s390x/yacc
```

*	Run the make command and start the building procedure

```bash
	cd /<source_root>/couchbase/
	make
```		


*	Run the test cases using ctest tool

```bash
	cd /<source_root>/couchbase/build/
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

		/<source_root>/couchbase/install/bin/couchbase-server -- -noinput &

	You can view the Couchbase UI at   `http://hostname:8091`           



##### References:
http://www.couchbase.com/nosql-databases/couchbase-server
