# Third-party licenses

rePlanable is built on, or ships, the following open-source software. Thank you to their authors.

## 1. OpenMove (MIT License)

rePlanable started from OpenMove: the pen and screen code (`src/vendor/openmove/pen.cpp`, `epfb.h`), the three-finger helper
(`rmreturn.c`), and the base of the on-screen keyboard and buttons are derived from it.

```
MIT License

Copyright (c) 2026 the OpenMove contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 2. Noto Sans KR and Noto Serif KR (SIL Open Font License 1.1)

The installer copies Noto Sans KR and Noto Serif KR (Regular, Bold) to the tablet for Korean text. The fonts are
unmodified, and each font file also carries its copyright notice and this license in its metadata.

Noto Sans KR: Copyright 2014-2021 Adobe (http://www.adobe.com/), with Reserved Font Name 'Source'.
Noto Serif KR: Copyright 2017-2024 Adobe (http://www.adobe.com/), with Reserved Font Name 'Source'.

```
This Font Software is licensed under the SIL Open Font License,
Version 1.1.

This license is copied below, and is also available with a FAQ at:
http://scripts.sil.org/OFL

-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font
creation efforts of academic and linguistic communities, and to
provide a free and open framework in which fonts may be shared and
improved in partnership with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply to
any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software
components as distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to,
deleting, or substituting -- in part or in whole -- any of the
components of the Original Version, by changing formats or by porting
the Font Software to a new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed,
modify, redistribute, and sell modified and unmodified copies of the
Font Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components, in
Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the
corresponding Copyright Holder. This restriction only applies to the
primary font name as presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created using
the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

## 3. Qt 6 (GNU Lesser General Public License v3)

rePlanable uses the Qt 6 libraries (Qt Core, Gui, Qml, Quick, Network) that are already on the reMarkable tablet.
It links to them dynamically and does not include or change them, so they can be replaced with any compatible version.
Qt is Copyright (C) The Qt Company Ltd. and other contributors. License: https://www.gnu.org/licenses/lgpl-3.0.html
Qt source code: https://download.qt.io/official_releases/qt/

## 4. xovi and qt-resource-rebuilder (GNU General Public License v3, separate programs)

For the rePlanable entry in the reMarkable app's side menu, the installer puts xovi into /home/root/xovi when the tablet
has none. It is the unmodified upstream release (xovi-aarch64.tar.gz of rm-xovi-extensions v19-23052026), run as a
separate program. rePlanable adds only data files for it (replanable.qmd, the menu entry that qt-resource-rebuilder
reads; replanable.rcc, the planner's screens; and systemd settings for the reMarkable app's service) and contains none
of its code. License: https://www.gnu.org/licenses/gpl-3.0.html
- xovi v0.3.3 (https://github.com/asivery/xovi)
- rm-xovi-extensions with qt-resource-rebuilder and qmldiff (https://github.com/asivery/rm-xovi-extensions,
  https://github.com/asivery/qmldiff)
The package's licenses/xovi folder has the license texts and the complete source of the exact versions installed.

## 5. Fonts on the tablet (used, not included)

English text uses EB Garamond and Noto Sans, which come with the reMarkable system (SIL Open Font License 1.1).
rePlanable loads them from the tablet and does not distribute them.

## 6. The installer's Python (included in the package)

The installer runs on its own copy of Python, so nothing needs to be installed on the PC. The package's `runtime`
folder holds these, unmodified; each one's license text is next to it (`LICENSE.txt` of Python, and the
`*.dist-info/licenses` folders of the libraries):

- Python 3.13 (Python Software Foundation License), as built by python-build-standalone
  (https://github.com/astral-sh/python-build-standalone, MPL 2.0 build scripts). Python includes OpenSSL (Apache
  License 2.0), SQLite (public domain), zlib, bzip2, xz, libffi, expat and mpdecimal under their own permissive
  licenses. Tcl/Tk (tkinter, IDLE) is removed from it.
- paramiko (GNU LGPL 2.1, https://github.com/paramiko/paramiko), shipped as its Python source, so it can be
  replaced with any compatible version.
- cryptography (Apache License 2.0 or BSD), bcrypt (Apache License 2.0), PyNaCl with libsodium (Apache License 2.0,
  ISC), cffi (MIT), pycparser (BSD) and invoke (BSD), which paramiko needs.
