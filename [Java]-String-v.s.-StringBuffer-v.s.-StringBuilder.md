Java 中的 String 是 immutable，那我們平常對 String 的操作，比方說：
<pre>
String str1 = "This ";
String str2 = "is ";
String str3 = "a ";
String str4 = "String";
str1.append(str2); // create a new String obj
str1.append(str3); // create another new String obj
str1.append(str4); // create another new String obj

System.out.println(str1); // This is a String
</pre>

或是

<pre>
String str1 = "This ";
String str2 = "is ";
String str3 = "a ";
String str4 = "String";
str1 = str1 + str2 + str3 + str4;
System.out.println(str1); // This is a String
</pre>

是怎麼回事？
背後原理是每次更改 String 的內容，都會產生一個新的 String object，那舊的 String object 怎麼辦？管他的，反正 Java 有 GC...。
但犧牲的就是效能，新版的 Java，e.g. JDK6，連接字串時，javac 其實會在底層使用 StringBuilder。理論上效能會好很多。
但在刷 Leetcode 344. Reverse String 的時候發現用 "+" 來做字串連接還是會 TLE，但直接使用 StringBuilder 就能 pass 了。

原因可能是[這篇](http://blog.dontcareabout.us/2013/04/java-stringbuilder.html)文章分析的，
<pre>
用 + 號連接字串時，每一次都會建立一個新的 StringBuilder instance。 這很容易導致效能下降，
因為要產生一堆用完就丟 instance， 而造成 garbage collector 的壓力。
</pre>

另外關於 StringBuffer， 他是線程安全的可變字符序列，文鄒鄒的其實看不太懂，反正意思是，他就是一個 Buffer，
每次對字串進行操作，你其實改變的是 StringBuffer 本身，而不是不斷地開出新的 String，然後更改引用對象。
使用方式類似：
<pre>
StringBuffer sb = new StringBuilder(“This is only a”).append(“ simple”).append(“ test”);
System.out.println(sb.toString()); // This is only a simple test
</pre>

StringBuilder 使用上也是差不多的概念：
<pre>
StringBuilder sb = new StringBuilder(“This is only a”).append(“ simple”).append(“ test”);
System.out.println(sb.toString()); // This is only a simple test
</pre>

只是說 StringBuffer 是 thread-safe， StringBuilder 不是 thread-safe。
所以 Performance 上， 通常 StringBuilder > StringBuffer > String 。

後話，[ptt](https://www.ptt.cc/bbs/java/M.1364828865.A.4B7.html) 上有一篇 follow up，寫得很棒！
主要是在講，不要在 loop 裡面做字串串接的動作，原因不是 String/StringBuilder的效能，
而是每次 iteration 都會開出新的 String/StringBuilder 實體，會變成效能瓶頸。
以 Reverse String 這題來講，其實不用直接硬刻一個 loop，直接用下面的寫法就可以了
<pre>
StringBuilder sb = new StringBuilder(s);
return sb.reverse().toString();
</pre>

另外，遇到很長的 String，用一個 loop 逐一 traverse 當中的 char，使用 charAt(i) 比較花時間，
建議的方法是在 loop 之前先把整個 String 透過 toCharArray() 的方式整個轉成 char[]，loop時直接透過 index 來存取。

結論：刷 Leetcode 請愛用 StringBuilder。

