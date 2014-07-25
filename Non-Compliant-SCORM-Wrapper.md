Use the following script below to "wrap" a non-compliant resource (like a PDF or video) in SCORM. This will complete upon launch, much like the VZLearn functionality.

```
!(function() {

  var api = (function(search) {
    var self = arguments.callee
      , container = search || window;
    if (!container.API) {
      if (container !== container.parent) {
        return self.call(this, container.parent);
      }
      if (container.opener !== null && (typeof container.opener !== "undefined") && !container.opener.closed) {
        return self.call(this, container.opener);
      }
    }
    return container.API;
  }).call(this);

  if (api && api.LMSInitialize("") === "true" && api.LMSSetValue("cmi.core.lesson_status", "passed") === "true" && +api.LMSGetLastError() === 0) {
    api.LMSCommit("");
    api.LMSFinish(""); 
  }

})();
```

