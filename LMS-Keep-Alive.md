```javascript
(function(global){

  if (!('keepalive' in global)) { global.keepalive = null; }

  var api = (function find_api(search){
    var container = search || global;
    if (!container.API) {
      if ('parent' in container && container.parent !== null && container !== container.parent) {
        return find_api(container.parent);
      }
      if ('opener' in container && container.opener !== null && (typeof container.opener !== "undefined") && !container.opener.closed) {
        return find_api(container.opener);
      }
    }
    return container.API;
  }).call(global);

  if (api && !global.keepalive && typeof window !== "undefined" && global === window) {
    global.keepalive = global.setInterval(function(){
      api.LMSSetValue("cmi.core.lesson_location", api.LMSGetValue("cmi.core.lession_location"));
      if (!api.LMSCommit("")) {
        global.clearInterval(global.keepalive);
      }
    }, 300000);
  }

})(this);
```