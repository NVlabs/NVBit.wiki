# Welcome to the NVBit wiki!

NVBit (NVidia Binary Instrumentation Tool) is a research prototype of a dynamic 
binary instrumentation library for NVIDIA GPUs.

NVBit provides a set of simple APIs that enable writing a variety of 
instrumentation tools. Example of instrumentation tools are: dynamic 
instruction counters, instruction tracers, memory reference tracers, 
profiling tools, etc.

NVBit allows writing instrumentation tools (which we call **NVBit tools**) 
that can inspect and modify the assembly code (SASS) of a GPU application 
without requiring recompilation, thus dynamic. NVBit allows instrumentation 
tools to inspect the SASS instructions of each function (\_\_global\_\_ or 
\_\_device\_\_) as it is loaded for the first time in the GPU. During this 
phase is possible to inject one or more instrumentation calls to arbitrary 
device functions before (or after) a SASS instruction. It is also possible to 
remove SASS instructions, although in this case NVBit does not guarantee that 
the application will continue to work correctly.

