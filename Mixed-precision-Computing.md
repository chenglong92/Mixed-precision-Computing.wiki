- [Reading Notes](#reading-notes)
  * [Accuracy and Stability of Numerical Algorithms, Nicholas J. Higham](#accuracy-and-stability-of-numerical-algorithms--nicholas-j-higham)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>
### Chapter 2: Floating Point Arithmetic

(1) rounding versus chopping: rounding - to the nearest; chopping - to the nearest but satisfy |fl(x)| <= |x|; 

(2) Computer chip designs can be tested in two main ways: by software simulations and by applying formal verification techniques. Formal verification aims to prove mathematically that the chip design is correct, and this approach has been in use by chip manufactures for some time. 

(3) For most modern computers, it is a rule of thumb that a floating point **addition** and **multiplication** take about the same amount of time, while a floating point **division** is **2-10** times slower, and a **square root** operation (in hardware) is **1-2** times slower than a division. 