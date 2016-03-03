### Front-end asset installer
To be a good tool for web developers, npm needs to provide good tools for use in building web sites, but at the same time should prioritize supporting existing workflows and being agnostic about how front-end applications are bundled and deployed.
- add new install step for guaranteed flat install
- consistent and repeatable conflict resolution strategy
- hook to call out to front-end packaging tools (browserify, webpack, atomify)
- [`#9456`](https://github.com/npm/npm/issues/9456): @seldo really wants `npm clone`, which is a way to download a tarball, unpack it, and stop
- how about adding a "webDependencyList" or "externalDependencyList" field to package.json? has a 'url' field to download asset and 'file' field to save it (with mkdirp implied).  i implemented a real-world npm-postinstall script @ https://github.com/kaizhu256/node-swagger-lite/blob/b8db3ab4b334d364089d2d11be708aa35886b1bd/index.js#L1630.  would look like following:
```
{
      "webDependencyList": [{
          "file": "external/assets.swgg.bootstrap.css",
          "url": "https://raw.githubusercontent.com/twbs/bootstrap/v3.3.6/dist/css/bootstrap.min.css"
      }, {
          "file": "external/assets.swgg.datatables.css",
          "url": "https://cdn.datatables.net/t/dt/jszip-2.5.0,pdfmake-0.1.18,dt-1.10.11,af-2.1.1,b-1.1.2,b-colvis-1.1.2,b-html5-1.1.2,b-print-1.1.2,cr-1.3.1,fc-3.2.1,fh-3.1.1,kt-2.1.1,r-2.0.2,rr-1.1.1,sc-1.4.1,se-1.1.2/datatables.css"
      }]
}
```
