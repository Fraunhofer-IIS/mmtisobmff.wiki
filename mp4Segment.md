# About
The **[mmtisobmff][]** repository provides a command-line program that takes a fragmented MP4 file as input and adds a 'sidx' box, resulting in a segmented MP4 file. Each fragment will result in one segment.

# How to build

To build `mp4Segment` set `mmtisobmff_BUILD_BINARIES` variable while configuring the project using CMake :
  ```
  $ cmake -S mmtisobmff -B build -DCMAKE_BUILD_TYPE=Release -Dmmtisobmff_BUILD_BINARIES=ON
  ```
Read [build instructions](Build-instructions) to learn how to configure and build the project.

If the build process is successfully finished, **mp4Segment** can be found in the _build/bin_ folder

# Usage
  ```
  mp4Segment -if <InputFile-URI> -of <OutputFile-URI>
  ```

# Arguments

<dl>
  <dt><strong>-if &lt;path to input file&gt;</strong></dt>
  <dd>URI of fragmented input MP4 file.</dd>
  <dt><strong>-of &lt;path to output file&gt;</strong></dt>
  <dd>URI of the segmented MP4 output file.</dd>
</dl>


[mmtisobmff]: https://github.com/Fraunhofer-IIS/mmtisobmff
