`memset(&my_rect, '\0', sizeof(my_rect));` 

_The frees you from having to set values for every item in the structure_

## Defining Bits
*  Bits 0-2: Precedence.
*  Bit 3: 0 = Normal Delay, 1 = Low Delay.
*  Bits 4: 0 = Normal Throughput, 1 = High Throughput.
*  Bits 5: 0 = Normal Relibility, 1 = High Relibility.
*  Bit 6-7: Reserved for Future Use.

```c++
// Good code` 
const int LOG_FLAG_DU = 1 << 7;// Disable update`
const int LOG_FLAG_DS = 1 << 6;// Disable save`
const int LOG_FLAG_TSD = 1 << 5;// Target save disabled`
const int LOG_FLAG_ETC = 1 << 4; // Enable thres. comp
```


## Use Bit fields Carefully
```c++
struct timestamp {
   unsigned int flags:4;
   unsigned int overflow:4;
};
```
should be replaced by : 

```C++
struct timestamp {
   #if __BYTE_ORDER == __LITTLE_ENDIAN
      unsigned int flags:4;
      unsigned int overflow:4;
   #elif __BYTE_ORDER == __BIG_ENDIAN
      unsigned int overflow:4;
      unsigned int flags:4;
   #else
      # error"Please fix <bits/endian.h>"
   #endif
};
```

##Learning From The Linux Kernel List Functions
* **The Problem:** There are lots of ways of creating a linked list. There are only a few good ones.
* **The Hack:** The Linux kernel's linked list implementation. (See the file /usr/include/linux/list.h in any kernel source tree.)

\begin{equation}
  a^2+b^2=c^2
\end{equation}

##[Safety Hacks](SafetyHacks)


