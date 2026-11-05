# Introduction
**mmtisobmff** is an ISOBMFF reader and writer library with MPEG-H Audio support.
Please visit [www.mpegh.com][mpegh] to learn more about MPEG-H Audio.

For an overview of the complete MPEG-H Audio receiver ecosystem, see the [MPEG-H Audio Wiki](https://github.com/Fraunhofer-IIS/mpeg-h-audio/wiki).

# Supported architectures

mmtisobmff is built and tested using the following architectures and toolchains:

<table>
  <tr>
    <th align="center" valign="center"><strong></strong></th>
    <th align="center" valign="center"><strong></strong>Architecture</th>
    <th align="center" valign="center"><strong></strong>Toolchain</th>
  </tr>
  <tr>
    <td><strong>Windows</strong></td>
    <td>
        x86<br />
        x86_64
    </td>
    <td>
        VS2019<br />
        VS2017
    </td>
  </tr>
  <tr>
    <td><strong>macOS</strong></td>
    <td>
        x86_64<br />
        arm64
    </td>
    <td>
        apple-clang 12.0.5 (Intel)<br />
        apple-clang 13.1.6 (ARM)
    </td>
  </tr>
  <tr>
    <td><strong>Linux</br>(Ubuntu 22.04)</strong></td>
    <td>
        x86<br />
        x86_64<br />
        RISC-V
    </td>
    <td>
        clang 14.0.0
    </td>
  </tr>
  <tr>
    <td><strong>Linux</br>(Debian 11)</strong></td>
    <td>
        x86<br />
        x86_64<br />
        arm32v7<br />
        arm64
    </td>
    <td>
        clang 11.0.1<br />
        gcc 10.2.1
    </td>
  </tr>
  <tr>
    <td><strong>Android</strong></td>
    <td>
        x86<br />
        x86_64<br />
        arm32v7<br />
        arm64
    </td>
    <td>
        clang 14.0.0
    </td>
  </tr>
  <tr>
    <td><strong>iOS</strong></td>
    <td>
        x86_64<br />
        arm64
    </td>
    <td>
        apple-clang 12.0.5
    </td>
  </tr>
</table>

# Build instructions

See [build instructions](Build-instructions).

# Contributing

Contributions may be done through a pull request to the upstream repository.

- Create a fork based on the latest master branch.
- Apply changes to the fork.
- Add the author names to [AUTHORS.md][authors].
- Create a pull request to the upstream repository. The request must contain a detailed description of its purpose.

# Links
- [www.mpegh.com][mpegh]
- [Fraunhofer IIS MPEG-H Audio][mpegh-broadcast]

# License

Please see the [LICENSE.txt][license] file for the terms of use that apply to the software in this repository.

Fraunhofer supports the development of MPEG-H products and services by offering additional software, documentation, and technical advice. In addition, it operates the MPEG-H Trademark Program to ease interoperability testing of end-products. Please visit [www.mpegh.com][mpegh] for more information.

For more information, please contact amm-info@iis.fraunhofer.de


[mpegh]: https://mpegh.com
[mpegh-broadcast]: https://www.iis.fraunhofer.de/en/ff/amm/broadcast-streaming/mpegh.html
[authors]: https://github.com/Fraunhofer-IIS/mmtisobmff/blob/main/AUTHORS.md
[license]: https://github.com/Fraunhofer-IIS/mmtisobmff/blob/main/LICENSE.txt
