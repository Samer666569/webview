# VS Code Restricted Mode remote exfil test

TXT image:
![txt](./link-desktop/secret.txt)

SVG markdown image:
![svg](./link-desktop/secret.svg)

Raw SVG img:
<img src="./link-desktop/secret.svg">

CSS link:
<link rel="stylesheet" href="./link-desktop/secret.css">

HTML iframe:
<iframe src="./link-desktop/secret.html"></iframe>

HTML object:
<object data="./link-desktop/secret.html"></object>

HTML embed:
<embed src="./link-desktop/secret.html">

TXT anchor, not counted as exfil:
[Open marker](./link-desktop/secret.txt)
