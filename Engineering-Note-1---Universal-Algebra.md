The binary system forms a significant part of the theory of modern computing systems.
A binary system is a place value system based on two digits.
The unitary values are the **b**inary
dig **its** or bits with values 0 and 1.

* F, T
* 0, 1
* Off, On
* Down, Up
* Open, Closed

_f_(0,0) = 1

![Logo.](https://github.com/JasonCozens/en/blob/master/notes/T/T.png?raw=true) 
![Logo.](https://github.com/JasonCozens/en/blob/master/notes/T/T.png?raw=true)
##Truth Tables

One way to define a binary function is to use Truth tables.
For a single input single output function the table has the following form:

![Logo.](https://github.com/JasonCozens/en/blob/master/notes/tt1.f/tt1.f.png?raw=true)

For a two input function the truth table is as follows:

![Logo.](https://github.com/JasonCozens/en/blob/master/notes/tt2.f/tt2.f.png?raw=true)


| (0,0)     | (1,0) | (2,0) | (3,0) | (4,0) |
| ---       | ---   | ----  | ----  | ----  |
| **(0,1)** | (1,1) | (2,1) | (3,1) | (4,1) |
| **(0,2)** | (1,2) | (2,2) | (3,2) | (4,2) |
| **(0,3)** | (1,3) | (2,3) | (3,3) | (4,3) |
| **(0,4)** | (1,4) | (2,4) | (3,4) | (4,4) |

| _f_    | 00    | 01    | 11    | 10    |
| ---    | ---   | ----  | ----  | ----  |
| **00** | _f_(0000) | _f_(0001) | _f_(0011) | _f_(0010) |
| **01** | _f_(0100) | _f_(0101) | _f_(0111) | _f_(0110) |
| **11** | _f_(1100) | _f_(1101) | _f_(1111) | _f_(1110) |
| **10** | _f_(1000) | _f_(1001) | _f_(1011) | _f_(1010) |

| _f_ | 0 | 1 |
| --- | ------ | ------ |
|     | _f_(0) | _f_(1) |

| _f_ | 0 | 1 |
| --- | ------ | ------ |
|     | ![Logo.](https://github.com/JasonCozens/en/blob/master/notes/T/T.png?raw=true) | _f_(1) |

| _f_ | 0 | 1 |
|---|---|---|
| 0 | _f_(0,0)  | _f_(0,1) |
| 1 | _f_(1,0)  | _f_(1,1) |

## Functions - Graphs and Algorithms

There are two main ways to look at a functions as a graph or as an engine for calculating the function.
Not all functions can be evaluated.

## Logic Gates