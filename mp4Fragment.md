# About
The **[mmtisobmff][]** repository provides a command-line program that takes a plain MP4 file as input and outputs a remuxed, fragmented MP4 file.

# How to build

To build `mp4Fragment` set `mmtisobmff_BUILD_BINARIES` variable while configuring the project using CMake :
  ```
  $ cmake -S mmtisobmff -B build -DCMAKE_BUILD_TYPE=Release -Dmmtisobmff_BUILD_BINARIES=ON
  ```
Read [build instructions](Build-instructions) to learn how to configure and build the project.

If the build process is successfully finished, **mp4Fragment** can be found in the _build/bin_ folder

# Usage
  ```
  mp4Fragment -if <InputFile-URI> -of <OutputFile-URI> -fd <fragmentDuration> [-t <type>]
  ```

# Arguments

<dl>
  <dt><strong>-if &lt;path to input file&gt;</strong></dt>
  <dd>URI of plain input MP4 file.</dd>
  <dt><strong>-of &lt;path to output file&gt;</strong></dt>
  <dd>URI of the fragmented MP4 output file.</dd>
  <dt><strong>-fd &lt;fragment duration&gt;</strong></dt>
  <dd>Duration of the fragment in track timescale. If 0 every SyncSample will trigger a new fragment.</dd>
  <dt><strong>-t &lt;fragmentation type&gt; (optional)</strong></dt>
  <dd>Type of fragmentation. Default: Just fragmenting, sidx: Write SIDX box.</dd>
  <dt><strong>-force (optional)</strong></dt>
  <dd>Forcefully disable the sync sample check. Default: Fragment needs to start with a sync sample</dd>
</dl>

# Example

```
mp4Fragment -if inputPlain.mp4 -of outputFrag.mp4 -fd 40
```
```
mp4Fragment -if inputPlain.mp4 -of outputFragSidx.mp4 -fd 20 -t sidx
```

[mmtisobmff]: https://github.com/Fraunhofer-IIS/mmtisobmff
