# Technology Demonstrated

## Covered

* Can run C++ WASM code in main thread
* Can run C++ WASM code in a worker thread (`new Worker("path/to/compiled.js");`)
* Can load C++ WASM code from a JavaScript worker thread entry via `importScripts("path/to/compiled.js");` (note: there are some gotchas with paths here)

## Not Covered

* Using `onmessage` and/or `postMessage` from C++, (https://emscripten.org/docs/porting/connecting_cpp_and_javascript/embind.html#embind) haven't found an example to compare to that tries to do this
* Using "WASM Audio Worklets" feature: https://emscripten.org/docs/api_reference/wasm_audio_worklets.html#wasm-audio-worklets

Although it seems _possible_ to glue just about any C++ interaction to JavaScript and vice versa, there isn't anything compelling in the emscripten ecosystem yet for DOM control and general end-to-end control that doesn't rely on literal JavaScript code embedded in the C++ code.

# Verdict

The C++ WASM build-system and project workflow integration has been pushed far enough such that if WASM is warranted for application performance, it can be used.