- [Substring](#substring)
  * [Ex.28 Implement strStr()](#ex28-implement-strstr--)
- [Prefix and Suffix](#prefix-and-suffix)
- [Regular Expression](#regular-expression)
- [Trie](#trie)
- [Others](#others)
  * [Ex6.ZigZag  Conversion](#ex6zigzag--conversion)
# String
## Substring
### Ex.28 Implement strStr()
Bruto Force
```
  public int strStr(String haystack, String needle) {
        if(needle.equals("")) return 0;
        char[] need=needle.toCharArray();
        char[] hays=haystack.toCharArray();
        for(int i=0;i<hays.length-need.length+1;i++){
            int j=0;
            for(;j<need.length;j++){
                if(need[j]!=hays[i+j])
                    break;
            }
            if(j==need.length) return i;
        }
        return -1;
    }
```
## Prefix and Suffix
## Regular Expression
## Trie
## Others
### Ex6.ZigZag  Conversion
Convert the string using StringBuffer each row. Read the string from vertical down and incline upward.Time complexity and space complexity both O(n).
```
class Solution {
    public String convert(String s, int numRows) {
        StringBuffer[] sb=new StringBuffer[numRows];
        for(int i=0;i<numRows;i++) sb[i]=new StringBuffer("");
        char[] str=s.toCharArray();
        int len=str.length;
        int c=0;
        while(c<len){
          for(int i=0;i<numRows&&c<len;i++){
              sb[i].append(str[c++]);
          }
          for(int i=numRows-2;i>=1&&c<len;i--){
              sb[i].append(str[c++]);
          }
        }
        for(int i=1;i<numRows;i++) sb[0].append(sb[i]);
        return sb[0].toString();  
        
    }
}
```