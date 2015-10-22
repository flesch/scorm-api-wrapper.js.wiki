```javascript
(function(global){

  if (!('__keepalive__' in global)) { global.__keepalive__ = null; }

  var api = (function find_api(search){
    var container = search || global;
    if (!container.API) {
      if ('parent' in container && container.parent !== null && container !== container.parent) {
        return find_api.call(this, container.parent);
      }
      if ('opener' in container && container.opener !== null && (typeof container.opener !== "undefined") && !container.opener.closed) {
        return find_api.call(this, container.opener);
      }
    }
    return container.API;
  }).call(global);

  if (api && !global.__keepalive__ && typeof window !== "undefined" && global === window) {
    global.__keepalive__ = global.setInterval(function(){
      api.LMSSetValue("cmi.core.lesson_location", api.LMSGetValue("cmi.core.lession_location"));
      if (!api.LMSCommit("")) {
        global.clearInterval(global.__keepalive__);
      }
    }, 300000);
  }

})(this);
```