# IBM Open Enterprise SDK for Go, VNext (Beta 1 Release)

This build is for INTERNAL IBM USE ONLY.  Please DO NOT redistribute.

This package contains an internal build of Go that should run on z/OS 2.4 and later.

## WHAT WORKS
- In general, most functionality works
- Standard libraries are functional, with additional IBM ports (See the following section "Using the IBM z/OS specific extended modules")
- Basic cgo functionality

## WHAT DOESN'T
- Callback from C to Go (using cgo)
- Nested C macro expansion does not work
- Access C file scope variables (using cgo)
- Signal handling from C (using cgo)
- Plug-in support
- The following go tool commands: addr2line, cover, objdump, oldlink, trace

## INSTALLATION AND USAGE

### Prerequisites

#### Hardware requirements
- z15™
- z14®/z14 model ZR1
- z13®/z13s®
- zEnterprise® EC12/BC12

#### Software requirements
- z/OS UNIX System Services enabled on any of the following operating system:
  - z/OS 2.4 or later with the following APARs:
    - [OA59780](https://www.ibm.com/support/pages/apar/OA59780)
    - [PH30936](https://www.ibm.com/support/pages/apar/PH30936)
  - This driver will work on z/OS 2.3, but this is not supported.

- For using cgo (CGO_ENABLED=1)
  - XL C/C++ 2.4.1 for z/OS 2.4 with the following APAR:
    - [PH27303](https://www.ibm.com/support/pages/apar/PH27303)
  - Information on Getting Started with XL C/C++ V2.4.1 for z/OS V2.4 can be found here: https://www.ibm.com/support/pages/sites/default/files/inline-files/$FILE/GI13580000_0.pdf

- Rocket bash 4.x or later is required. Must also be available on your PATH
  - Rocket bash is available for download at [Bash for z/OS](https://www.rocketsoftware.com/product-categories/mainframe/bash-zos) on the Rocket website.

### Installing Go

IBM Open Enterprise SDK for Go is available in two installation formats, SMP/E and PAX. Select the installation format that applies to you

#### Install the compiler PAX archive file
- 250 MB is required to download the PAX archive file.
- Minimum 850 MB is required to extract and install Go.
- Create a directory <mydir> to hold the extracted PAX files.
- Unpax the downloaded file with the following command:
```
$ cd <mydir>
$ pax -p p -r -f <path to downloaded paxfile>
```

#### Installing the compiler SMP/E edition

Specific installation requirements and instructions for the product can be found in chapters 5 and 6 of the Program Directory.  For information on the latest APAR fixes, go to ShopZ.

### Configuring the compiler

- If you use CGO, export COMPILER_PATH=\<path to xlclang command\>, e.g. export COMPILER_PATH=/home/sample/local/xlcpp/bin
- If you do not use CGO, you can skip the part involving the C compiler, i.e. Do not set COMPILER_PATH
- Source the script go/etc/envsetup
  - Add the following line in your .bashrc file to source this script each time you login

  ```
  export COMPILER_PATH=<path to xlclang command>
  . <go installation path>/go/etc/envsetup
  ```
- Reload your bash profile
- Run **go version** to ensure Go compiler is set up correctly. You can also build and run sample Go programs in the following directory:

  ```
  <go installation path>/go/doc/play
  
  ```
  
### Using the IBM z/OS specific extended modules
There are several "extended" modules that have been ported to z/OS and upstreamed: 

  ```
golang.org/x/net 
golang.org/x/sys 
golang.org/x/term
  ```
It is likely that the module or package you try to port to z/OS will require you to use one or more of these extended modules.
If so, you will see a corresponding entry in the module's go.mod file. If there is no go.mod file you can create one with:

  ```
  go mod init
  ```

If your go.mod file does contain a refrence to one of the above extended modules, you may have to update the version number to be one that inclued the zos extensions. The easiest way to do this is to replace the version number with the word "latest." Then when you execute

  ```
  go install
  ```
The version number will be updated automatically to the latest.

There are two other situations to consider: the possibility of go.mod files in submodules of /home/robin/earlybird and vendoring.
##### Submodules: 
Search out go.mod files in your subdirectories but not anywhere in a directory called "vendor". If you find one go.mod file, update the version as described above.

##### Vendoring:
If your module has a subdirectory called "vendor", then it employs vendoring to keep dependency versions stable. This means anytime you update go.mod (including with the go mod edit command), you must execute the following command:
  ```
go mod vendor
  ```
This will cause Go compiler to replicate dependencies in the vendor directory. This will include updated versions of sys, net, and term.

### Porting applications to z/OS

When porting applications to z/OS, there are certain things to look out for. See the following guide for details: https://github.ibm.com/open-z/go-on-zos/blob/master/porting/README.md.

#### Additional application porting example

See the following document for porting gRPC to z/OS: https://github.ibm.com/open-z/go-on-zos/blob/master/porting/gRPC%20port.docx.

## Known issues and limitations

IBM Open Enterprise SDK for Go has the following known issues or limitations:
  - Plugins are not supported on z/OS.
  - The following cgo functionality is not supported on z/OS:
    - Accessing C file scope variables
    - Callback from a C program to Go
    - Signal handling from C

## FAQs
1.  When running the Go compiler, why do I get the following error: Certificate signed by unknown authority? 
  - The SSL_CERT_FILE environment variable is not set correctly. 
  - Source the envsetup again (. envsetup in go/etc).

2. Why do I keep getting messages about finding / downloading x/sys/unix, x/crypto or x/net?
  - You might forget to run go mod vendor.
  - Change minimum Go version to the current release of the compiler.

3. Why do I get an error message saying that running clang failed?
  - Check to see if you properly sourced the envsetup script
  - Check to see if you are using the required version of bash.

4. Why does the package have a Uix version of the file but no z/OS build tag, which usually manifests as undefined errors? 
  - Add z/OS to + build line at top of the file.

5. Why does the package only have a Linux version of the file, but all functionality used in file exists on z/OS, which usually manifests as undefined errors? 
  - Add z/OS to + build line at top of the file. 

6. Why does the function use Syscall(…) or RawSyscall(...), which usually manifests as undefined errors? 
  - This is not supported on z/OS. You need to make z/OS version of function / read API. 
  
## REPORTING PROBLEMS, REQUESTING ENHANCEMENTS

If you encounter problems or would like to discuss enhancements, reach out the dev team on slack:  #go-ama

You can also report problems via an issue in this repository:  https://github.ibm.com/open-z/go-on-zos.
Feel free to open issues and be sure to include all the details requested in the template.
