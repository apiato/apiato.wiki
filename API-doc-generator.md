#API Documentation Generator
Generate an API Documenation from the DocBlock in the Routes files.

### Requirement

MEGA API is using the [Api Doc Js](http://apidocjs.com/) tool, to read the PHP DocBlock and generate an HTML Documentation. 

*(so make sure you have [ApiDocJs](http://apidocjs.com/#install) installed first).*


### Convention
As convention, all the Endpoints DocBlocks should be written in the Routes files.


### Usage

1 - Run this command from the root directory of the Laravel installation `server/`:

```shell
apidoc -f .php -i src -o public/documentation
```

>Every time you do changes in the DocBlock of the Routes file you need to run this command.

2 - visit this domain `http://api.mega.pro/documentation/`

### Reusable DockBlocks across different Routes files
The reusable DocBlocks can be defined in this file `server/src/Services/ApiDocs/ApiDocs.php`, they will automatically be detected and used in any of your routes files.

### Documentation Code
The documentation code is in `server/public/documentation`


### Documentation Configuration
Edit the `apidoc.json` file on the root of your project.

```json
{
  "name": "MEGA API",
  "version": "1.0.0",
  "description": "MEGA API Description",
  "title": "MEGA PRO TITLE",
  "url" : "https://api.mega.pro"
}
```