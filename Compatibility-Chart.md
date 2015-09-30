# Confirmed

| *Browser*          | *asSvg*   | *asPng*                     |
|--------------------|-----------|-----------------------------|
| Chrome 45          | yes       | yes                         |
| Chrome for Android | yes       | yes                         |
| Opera 32           | yes       | yes                         |
| Firefox 40         | FileSaver | FileSaver                   |
| IE 11              | FileSaver | no*                         |
| Safari 5           | yes       | no*                         |
| Safari 6           | yes       | no*                         |
| Edge               | FileSaver | FileSaver, canvas-toBlob.js |

* Security issue reported converting canvas to Blob.

# Unconfirmed

| Browser            | asSvg              | asPng              |
|--------------------|--------------------|--------------------|
| Firefox < 20       | FileSaver, Blob.js | FileSaver, Blob.js |
| IE 10              | FileSaver          | no                 |
| Opera < 15         | FileSaver, Blob.js | FileSaver, Blob.js |