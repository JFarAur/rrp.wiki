## What RRP Solves
The R2A03 Recompiler Project aims to make simulation of the R2A03 microprocessor lightning-fast. Traditional emulators suffer from all the performance quirks of the host architecture, in addition to simulating an entire guest processor. With RRP, R2A03 instructions are statically translated to the host architecture's instructions, generating a huge performance increase.

##Comparison to Existing Software
qnes is the start of a "traditional" emulator I began writing a few years ago. It is a fully-featured R2A03 simulator but lacks the other features that would make it a full-fledged NES emulator. In casual benchmarks, RRP-recompiled binaries performed about 40x faster than on qnes.

##Technology
RRP is written in C++ and based on LLVM. LLVM affords a very powerful compilation engine for x86, as well as its renowned optimizations. By using LLVM we can focus on parsing the R2A03 instructions and leave the compilation to LLVM.

##End Product
What we hope to achieve is NES emulation by completely statically recompiled ROM images. RRP will eventually be able to produce .exe or ELF images from NES ROMs which run lightning-fast.

Static recompilation is an area which seems undocumented and new, so I also hope to lay the groundwork for future recompiling software.