Dragonfly uses the `K&R`coding style setting in Eclipse, standard indent is 2 spaces.


## Data Types

For everything except maybe array indices and loop counters, we should use C types defined in `stdint.h` such as:

* `uint8_t` instead of `char`
* `int32_t` instead of `int`
* `float32_t` instead of `float`

this way there is no confusion as to which type we are really using.

### Floating point

Read [10 useful tips to using the floating point unit on the ARM® Cortex®-M4 processor](http://community.arm.com/docs/DOC-7544).
 * The hardware FPU supports `float` but not `double`
 * Avoid using floating point calculation in `ISR`s.
 * We can select which  IEEE-754 rounding mode to use with the `fesetround` function??

## Naming
### Capitalisation
We use the following conventions for naming code:
* Variables begin with lowercase, every new word is uppercase: 
 * `uint8_t myVariable`
* Function names begin with uppercase, every new word is uppercase: 
 *`void MyFunction(void)`
* Structs begin with uppercase:
 * `struct MyStruct {
  uint8_t firstMember;
  uint8_t secondMember;
};`
* typedefs begin with uppercase `typedef uint32_t TimerHandle;`
* enum and #define are allcaps with underscores:
 * `enum { MY_ENUM = 0x2 };`
 * `#define MY_STRING "Danger, Will Robinson!"`
 * We prefer enum above #define for numbers.

### Choice of names
* A function name must contain a verb
* Pairs of functions that do the reverse operation should use antonyms.
 * start - stop
 * begin - end
 * open - close
 * set up - tear down
 * assemble - dismantle
 * init - deinit

### Path names
* File names use underscore: `my_file.txt`
* Directorries use dash: `my-directory-001`

## Include files
 * We only use base names in `#include`statements, like so:
  * `#include "myinclude.h"`
  * never `#include "somepath/myinclude.h"`
 * Every include file must compile. That is, a C file only having the statement `#include "myinclude.h"` should always compiles.
  * That means that in practice, every include file must include everything it needs to compile.
  * The benefit is that include files cease to be sensitive to reordering and this makes refactoring easier should it ever be necessary.
 