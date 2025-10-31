*Example where constexpr is used to initialize at compile time an array*
Code adapted from Shawn's DSP Tutorials. In particular, I started from this link. [link](https://sestevenson.wordpress.com/2009/10/08/implementation-of-fir-filtering-in-c-part-2/) 
- The first relevant change is in the initialization of _coeffs_ variable, done by exploiting constexpr described by the
C++14 standard. The second change is in the number of samples that can be handled by a function call. Here, we assume
a single sample per function call.

- Another important thing is the use of the gcem library: [link](https://github.com/kthohr/gcem)

- This is the resulting code: [coef1.cpp](https://github.com/user-attachments/files/23265387/coef1.cpp)
