# Introduction to Web assembly

### What it is?
WebAssembly or wasm is a new portable size and load-time-efficient format suitable for compilation to the web browsers. WebAssembly Leverages the underlying native hardware, such as PE and memory to scale efficiently. We will learn about Web Assembly which is a bytecode specification for writing performant, browser agnostic web components. It is a new cross-browser, portable assembly and binary format for web application. We will cover how to take native code in C/C++ build it to the Web Assembly format, and then call it directly from JavaScript on any webpage. The two main benefits that this brings are a sizable performance increase for data-heavy applications, as well as opening the browser up to other languages. 

### What are the benefits over asm.js? 
There are two main benefits WebAssembly provides:

1. The kind of binary format being considered for WebAssembly can be natively decoded much faster than JavaScript can be parsed (experiments show more than 20× faster). On mobile, large compiled codes can easily take 20–40 seconds just to parse, so native decoding (especially when combined with other techniques like streaming for better-than-gzip compression) is critical to providing a good cold-load user experience.

2. By avoiding the simultaneous asm.js constraints of AOT-compilability and good performance even on engines without specific asm.js optimizations, a new standard makes it much easier to add the features 🦄 required to reach native levels of performance.
![Courtesy: websight](https://raw.githubusercontent.com/ranadeepbhuyan/emsdk-samples/master/template/websight.gif)

### Currently 
![](https://github.com/ranadeepbhuyan/emsdk-samples/blob/master/template/Screen%20Shot%202018-06-08%20at%2010.22.40%20PM.png)

![](https://github.com/ranadeepbhuyan/emsdk-samples/blob/master/template/Screen%20Shot%202018-06-08%20at%2010.22.51%20PM.png)

### Compiling
![](https://github.com/ranadeepbhuyan/emsdk-samples/blob/master/template/Screen%20Shot%202018-06-08%20at%2010.23.01%20PM.png)

![](https://github.com/ranadeepbhuyan/emsdk-samples/blob/master/template/Screen%20Shot%202018-06-28%20at%2010.45.53%20AM.png)

### Target state
![](https://github.com/ranadeepbhuyan/emsdk-samples/blob/master/template/Screen%20Shot%202018-06-08%20at%2010.22.32%20PM.png)

![](https://github.com/ranadeepbhuyan/emsdk-samples/blob/master/template/Screen%20Shot%202018-06-08%20at%208.34.30%20PM.png)
