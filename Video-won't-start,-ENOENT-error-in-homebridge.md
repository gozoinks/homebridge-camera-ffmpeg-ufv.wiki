# Problem

Video won't start, but snapshots load without error.

This error appears on the homebridge console when trying to view a camera on an iOS device:

```
events.js:160 throw er; // Unhandled 'error' event ^ 
Error: spawn ffmpeg ENOENT 
at exports._errnoException (util.js:1020:11) 
at Process.ChildProcess._handle.onexit (internal/child_process.js:193:32) 
at onErrorNT (internal/child_process.js:367:16) 
at _combinedTickCallback (internal/process/next_tick.js:80:11) 
at process._tickCallback (internal/process/next_tick.js:104:9)
```

# Solution

Make sure the ffmpeg binaries are installed. For example, on an ubuntu or debian system, run `apt-get install ffmpeg`.


# Background

The npm package for ffmpeg installs node modules to support ffmpeg, but it does not install the required ffmpeg binaries. Those must be installed separately. 

The procedure for installing ffmpeg binaries varies by system. Not all systems provide a package for ffmpeg.