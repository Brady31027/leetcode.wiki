#### Problem Type
* Longest Palindromic Subsequence
  * What matter is char order
  * <pre>
     Given s = 1 5 2 4 3 3 2 4 5 1,
         LPS = 1 5   4 3 3   4 5 1
    </pre>
  * Output subsequence is not necessary to be a substring
  * Use **DP** to solve this problem 
* Longest Palindromic Substring
  * We cannot slip any char in a subsequence
  * <pre>
     Input: "cbbdc"
     Output: "bb"
    </pre>
  * Manacher's Algorithm is preferred ( O(N) )
  * Algorithm
    * Define z function which z(i) output the palindromic radius based on center i
    * Given a palindromic string s, then s[i : i-z(i) - 1 : -1] == s[i : i+z(i) + 1 : 1]
      * if len(s) % 2 == 1: e.g. "aba", z(1) = 2 // ab  a 
      * if len(s) % 2 == 0: e.g. "cccc", z(1) == z(2) = 1 (**BUG**)
      * Conclusion: This method is not suitable for string with even length
      * Preprocessing: Add a constant char to the middle of every two chars
        * Because odd strings have even spaces, even strings have odd spaces
        * Odd + Even = Odd; Even + Odd = Odd
        * For every cases, the original string will be a longer string with odd length
      * Example, given a string "abaabaab"  
      * |   | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
        |:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:--:|:--:|:--:|:--:|:--:|:--:|:--:| 
        | s | a | b | a | a | b | a | a | b |   |   |    |    |    |    |    |    |    |
        | s'| . | a | . | b | . | a | . | a | . | b | .  | a  | .  | a  | .  | b  | .  |
        | z | 1 | 2 | 1 | 4 | 1 | 2 | 7 | 2 | 1 | 8 | 1  | 2  | 5  | 2  | 1  | 2  | 1  |
      * Explanation
        * z(0) = len(".") = 1
        * z(1) = len(".a") = 2
        * z(2) = len(".") = 1
        * z(3) = len(".a.b") = 4
#### References  
* http://www.csie.ntnu.edu.tw/~u91029/Palindrome.html