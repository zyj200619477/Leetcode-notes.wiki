- [Substring](#substring)
  * [Ex.28 Implement strStr()](#ex28-implement-strstr--)
  * [Ex.5 Longest Palindromic Substring](#ex5-longest-palindromic-substring)
  * [Ex.395 Longest Substring with At Least K Repeating Characters](#ex395-longest-substring-with-at-least-k-repeating-characters)
- [Prefix and Suffix](#prefix-and-suffix)
- [Regular Expression](#regular-expression)
- [Trie](#trie)
  * [Ex.208 Implement Trie (Prefix Tree)](#ex208-implement-trie--prefix-tree-)
  * [Ex.677 Map Sum Pairs](#ex677-map-sum-pairs) 
  * [Ex.211 Add and Search Word - Data structure design](#ex211-add-and-search-word---data-structure-design)
- [Others](#others)
  * [Ex6.ZigZag  Conversion](#ex6zigzag--conversion)
# String
## Substring
### Ex.5 Longest Palindromic Substring
Dynamic programming
Time and Space complexity both O(N^2)
```
public String longestPalindrome(String s) {
        if(s==null ||s.length()==0) return "";
        int len=s.length();
        boolean[][] dp=new boolean[len][len];
        String res = null;
        for(int i=len-1;i>=0;i--){
            for(int j=i;j<len;j++){
                dp[i][j] = (s.charAt(i)==s.charAt(j))&&(j-i<3 || dp[i+1][j-1]);
                if(dp[i][j]&&(res==null || j-i+1>res.length())){
                    res=s.substring(i,j+1);
                }
            }
        }
        return res;
    }
```
Expend aroung center.
Time Complexity O(n), space complexity O(1).
Calculate start and end according to odd or even length.
```
    public String longestPalindrome(String s) {
        if(s=="" ||s.length()==0) return "";
        int start=0;
        int end=0;
        int len=0;
        for(int i=0;i<s.length();i++){
            int len1=expandAroundCenter(s,i,i);
            int len2=expandAroundCenter(s,i,i+1);
            len=Math.max(len1,len2);
            if(len>end-start && len==len1){
                start=i-(len-1)/2;
                end=i+(len-1)/2;
            }
            if(len>end-start && len==len2){
                start=i-(len-1)/2;
                end=i+len/2;
            }
        }
        return s.substring(start,end+1);
    }
    private int expandAroundCenter(String s,int start,int end){
        while(start>=0 && end<s.length() && s.charAt(start)==s.charAt(end)){
            start--;
            end++;
        }
        return end-start-1;
    }
```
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
### Ex.395 Longest Substring with At Least K Repeating Characters
Solution 1: two pointers. Loop unique character from 0 to 26. If unique <= than u, move right pointer, if unique>u, move left pointer, update the len between right-left;
Time Complexity is O(n) since both pointer move exact once. Space Complexity is O(1) only store constant.
```
class Solution {
    public int longestSubstring(String s, int k) {
        int[] counts=new int[26];
        int max=0;
        for(int u=1;u<=26;u++){
            int left=0;
            int right=0;
            int unique=0;
            int korMore=0;
             Arrays.fill(counts,0);
            while(right<s.length()){
              if(unique<=u){
                  char c=s.charAt(right);
                  int r=c-'a';
                  counts[r]++;
                  if(counts[r]==1) ++unique;
                  if(counts[r]==k) ++korMore; 
                  ++right;
              }else{
                  char c=s.charAt(left);
                  int l=c-'a';
                  counts[l]--;
                  if(counts[l]==0) --unique;
                  if(counts[l]==(k-1)) --korMore;
                  ++left;
              }  
            
            if(unique==u &&korMore==u){
                max=Math.max(max,right-left);//not right-left+1 cause right already +1
            }
            }
          
        }
        return max;
    }
}
```
Solution 2:
basic idea it's to use those char which counting is smaller than k as a 'wall' and divide the string into two parts and use recursion on the two parts.
TimeComplexity is O(n),space is also O(n)
```
class Solution {
    public int longestSubstring(String s, int k) {
       char[] str = s.toCharArray();
       return divid(str,0,s.length(),k);
    }
    private int divid(char[] str,int start,int end,int k){
        if(end-start<k) return 0;
        //calculate the frequency of character in substring
        int[] fre=new int[26];
        for(int i=start;i<end;i++){
            int index=str[i]-'a';
            fre[index]++;
        }
        for(int i=0;i<26;i++){
            if(fre[i]<k &&fre[i]>0){        
            for(int j=start;j<end;j++){
                if(str[j]==(i+'a')){
                    int res1=divid(str,start,j,k);
                    int res2=divid(str,j+1,end,k);
                    return Math.max(res1,res2);
                }
            }  
            }
             
            
        }
        return end-start;
    }
}
```
## Prefix and Suffix
## Regular Expression
## Trie
### Ex.208 Implement Trie (Prefix Tree)
Solution 1:Array
```
class TrieNode{
        boolean isEndOfWord;
        TrieNode[] children;
        public TrieNode(){
            this.children=new TrieNode[26];
            this.isEndOfWord=false;
        }
}
class Trie {

    TrieNode root;
    /** Initialize your data structure here. */
    public Trie() {
        root=new TrieNode();
    }
    
    /** Inserts a word into the trie. */
    public void insert(String word) {
    TrieNode cur=root;
        for(char c:word.toCharArray()){
            if(cur.children[c-'a']==null)
                cur.children[c-'a']=new TrieNode();
            cur=cur.children[c-'a'];
        }
        cur.isEndOfWord=true;
    }
    
    /** Returns if the word is in the trie. */
    public boolean search(String word) {
        TrieNode cur=root;
        for(char c:word.toCharArray()){
            if(cur.children[c-'a']==null){
                return false;
            }
            cur=cur.children[c-'a'];
        }
        return cur.isEndOfWord;
    }
    
    /** Returns if there is any word in the trie that starts with the given prefix. */
    public boolean startsWith(String prefix) {
         TrieNode cur=root;
        for(char c:prefix.toCharArray()){
            if(cur.children[c-'a']==null){
                return false;
            }
            cur=cur.children[c-'a'];
        }
        return true;
    }
}
```
Solution 2 map 
Map<Character,TrieNode> children;
Similiary 
### Ex.677 Map Sum Pairs
### Ex.211 Add and Search Word - Data structure design
```
class TrieNode{
    boolean isEndOfWord;
    TrieNode[] children;
   public TrieNode(){
       this.children = new TrieNode[26];
       this.isEndOfWord=false;
   } 
}
class WordDictionary {
    TrieNode root;
    /** Initialize your data structure here. */
    public WordDictionary() {
        root = new TrieNode();
    }
    
    /** Adds a word into the data structure. */
    public void addWord(String word) {
        TrieNode[] c = root.children;
        for(int i = 0;i < word.length(); i++) {
            char cur = word.charAt(i);
            if(c[cur -'a'] == null) {
                c[cur-'a']=new TrieNode();
            }
            if (i == word.length() - 1) c[cur-'a'].isEndOfWord = true;
            c = c[cur-'a'].children;
        }
    }
    
    /** Returns if the word is in the data structure. A word could contain the dot character '.' to represent any one letter. */
    public boolean search(String word) {
      return dfs(word,0,root.children,root);
    }
    public boolean dfs(String word,int index, TrieNode[] dic,TrieNode pre){
        if(index==(word.length())) return pre.isEndOfWord;
        char c=word.charAt(index);
        boolean result = false;
        if(c=='.'){
            for(int i=0;i<26;i++){
                if(dic[i]!=null){
                    result =  result || dfs(word,index+1,dic[i].children,dic[i]);
                    if (result) {
                        return result;
                    }
                }
            }
        }else if(dic[c-'a']!=null){
            return dfs(word,index+1,dic[c-'a'].children,dic[c-'a']);
        }
        return false;
    }
        
}
```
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
### Ex6.ZigZag  Conversion
Walk problem, use an array to store direction. Time and space Complexity is O(m*n)
```
class Solution {
    public int[] findDiagonalOrder(int[][] matrix) {
        if(matrix == null || matrix.length == 0) return new int[0];
        int[][] dir = {{-1,1},{1,-1}};
        int d = 0;
        int m = matrix.length;//length of row;
        int n = matrix[0].length;
        int[] result = new int[m * n];
        int row = 0;
        int col = 0;
        for(int i=0; i<result.length; i++){
            result[i] = matrix[row][col];
            row += dir[d][0];
            col += dir[d][1];
            if( row >= m){
                row = m-1;
                col = col + 2;
                d = 1-d;
            }
            if(col >=n){
                col = n-1;
                row = row + 2;
                d = 1-d;
            }
            if(row < 0){
                row = 0;
                d = 1-d;
            }
            if(col < 0){
                col = 0;
                d = 1-d;
            }
        }
        return result;
    }
}
```