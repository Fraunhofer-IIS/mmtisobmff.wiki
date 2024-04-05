# About
The **[mmtisobmff][]** repository provides a command-line program that takes an MP4 file as input and prints its box structure.

# How to build

To build `printMP4` set `mmtisobmff_BUILD_BINARIES` variable while configuring the project using CMake :
  ```
  $ cmake -S mmtisobmff -B build -DCMAKE_BUILD_TYPE=Release -Dmmtisobmff_BUILD_BINARIES=ON
  ```
Read [build instructions](Build-instructions) to learn how to configure and build the project.

If build process is successfully finished, the MPEG-H decoder command-line tool **printMP4** can be found in the _build/bin_ folder.

# Usage
  ```
  $ build/bin/printMP4 <path to input MP4 file> [options]
  ```

<dl>
  <dt><strong>-if &lt;path to input file&gt;</strong></dt>
  <dd>relative or absolute path to an input MP4 file.</dd>
</dl>

Optionally the program takes an unsigned integer as second parameter. This parameter controls how many box entries are printed, e.g. for the sync sample table. The Default value is `20`.


[mmtisobmff]: https://github.com/Fraunhofer-IIS/mmtisobmff
