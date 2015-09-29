# Confirmed

| *Browser*  | *asSvg*   | *asPng*   |
|------------|-----------|-----------|
| Chrome 45  | yes       | yes       |
| Firefox 40 | FileSaver | FileSaver |
| IE 11      | FileSaver | no*       |
| Safari v5  | yes       | no*       |

* Security issue reported converting canvas to Blob.

# Unconfirmed

| Browser            | asSvg              | asPng              |
|--------------------|--------------------|--------------------|
| Firefox < 20       | FileSaver, Blob.js | FileSaver, Blob.js |
| Chrome for Android | Yes                | Yes                |
| IE 10              | FileSaver          | no                 |
| Opera 15+          | FileSaver          | FileSaver          |
| Opera < 15         | FileSaver, Blob.js | FileSaver, Blob.js |
| Safari > 6         | yes                | no                 |
| Edge               | yes                | yes                |