# Changes made in edX core

## Tinymce visual editor
We need to make few changes in our core to meet the AC of [LP-1257](https://philanthropyu.atlassian.net/browse/LP-1257)
1. common/lib/xmodule/xmodule/js/src/html/edit.coffee **(add heading1, heading2, custom body classes, plugins and enabled menubar)** 
2. common/static/css/tinymce-content-philu-overrides.css **(add new custom file)**
3. cms/envs/common.py **(link above .css file to tinymce pipeline)**
