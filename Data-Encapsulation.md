| 存取修飾元     | 權限        |
|:-------------:|:-----------:|
| default | 同一個 package 的 class 才可存取 |
| private | 同一個class才可存取 |
| protected | 同一個 package 的 class 才可存取，不同 package 要有繼承關係才可存取 |
| public | 皆可存取 |

| 存取修飾元 | 同一Class | 同一Package | 子類別 | 不同的Package |
|:---------:|:---------:|:-----------:|:------:|:------------:|
| default  | Y | Y | Y(同 package) |  |
| private | Y |  |  |  |
| protected | Y | Y | Y | Y(繼承) |
| public | Y | Y | Y | Y |

--  
References:  
[1] http://blog.xuite.net/andy19890411/Orz/33646696-%E3%80%90JAVA%E3%80%91%E5%AD%98%E5%8F%96%E4%BF%AE%E9%A3%BE%E5%85%83%E3%80%82  



