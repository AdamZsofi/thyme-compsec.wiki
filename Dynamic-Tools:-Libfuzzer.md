# Dynamic Tools: Libfuzzer

We used LLVM's libfuzzer for dynamic security testing of the native component.
This testing method showed us many weaknesses in the program, which we could patch.
There were many crashes which we did not document because they were caused by the same bug with very little modifications.
Most of the pages were heap overflow and segmentation faults, all of them because of false parameters in the CAFF files.
For example there was a bug, where it was assumed, that the header size is greater than 0, but if the input file contained a header size of 0, then the parser would access a negative index element of an array.