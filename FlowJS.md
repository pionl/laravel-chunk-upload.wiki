| Package | View | Javascript | handler class|
| ---- | ------- | --- | --- |
| [Github](https://github.com/flowjs/flow.js/) | [Source](https://github.com/pionl/laravel-chunk-upload-example/blob/master/example/resources/views/example/flow.blade.php) | [Source](https://github.com/pionl/laravel-chunk-upload-example/blob/master/example/resources/assets/js/flow.js) | FlowJSUploadHandler |

1. Read the official docs
2. Create the view as package requires 
3. Implement the basic flow.js code 


```javascript
var flow = new Flow({
    chunkSize: 1 * 1024 * 1024,
    simultaneousUploads: 3,
    testChunks: false,
    target: $fileUpload.data('url'),
    query: {
        _token: $('input[name=_token]').val(),
    },
});
```