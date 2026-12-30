# Third-party notices

## Bundled in this repository

### ONNX Runtime Web 1.22.0

Files: `depth/ort.js`, `depth/ort-glue.js`, and `depth/ort-0.bin` + `depth/ort-1.bin` (the `.wasm` file in two parts)
Source: <https://www.npmjs.com/package/onnxruntime-web/v/1.22.0>
Licence: MIT. Copyright (c) Microsoft Corporation.

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### Depth Anything, Small (8-bit ONNX version)

Files: `depth/model-0.bin` to `depth/model-4.bin`
Project: <https://github.com/DepthAnything/Depth-Anything-V2>
Licence: Apache License 2.0, in [licenses/Apache-2.0.txt](licenses/Apache-2.0.txt)

The model was converted to ONNX, reduced to 8-bit, and split into five parts. It was identified from its contents (a ViT-S encoder with a Depth Anything depth head), which don't record whether it is version 1 or 2.

## Loaded from the jsDelivr CDN, not bundled

| Library | Version | Licence |
|---|---|---|
| three | 0.186.1 | MIT |
| @sparkjsdev/spark | 2.4.0 | MIT |
| mp4-muxer | 5.2.2 | MIT |
