- [Math](#math)
  * [Ex7 - Reverse Integer](#ex7---reverse-integer)
- [Bit Manipulation](#bit-manipulation)
- [Count the existence of some types of numbers](#count-the-existence-of-some-types-of-numbers)
- [Random and sampling](#random-and-sampling)
- [Others](#others)
# Algebra
## Math
### Ex7 - Reverse Integer
Build the new integer digit by digit, but need to check overflow beforehand!
```
//pop operation:
pop = x % 10;
x /= 10;

//push operation:
temp = rev * 10 + pop;
rev = temp;
```
Check overflow:
* when rev is positive
  * if rev > MAXINT（Integer_MAX_VALUE) / 10, rev * 10 + pop is guaranteed to overflow
  *  if rev == MAXINT / 10, rev * 10 + pop will overflow iff pop > 7
* when rev is negative
  * if rev < MININT / 10, rev * 10 + pop is guaranteed to overflow
  * if rev == MININT / 10, rev * 10 + pop will overflow iff pop < -8
```
class Solution {
    public int reverse(int x) {
        int org = x, rev = 0;
        while (org != 0) {
            int pop = org % 10;
            if (rev > Integer.MAX_VALUE / 10 || (rev == Integer.MAX_VALUE / 10 && pop > 7))
                return 0;
            if (rev < Integer.MIN_VALUE / 10 ||(rev == Integer.MIN_VALUE / 10 && pop < -8))
                return 0;
            rev = rev * 10 + pop;
            org /= 10;
        }
        return rev;
    }
}
```
## Bit Manipulation
## Count the existence of some types of numbers
## Random and sampling
## Others