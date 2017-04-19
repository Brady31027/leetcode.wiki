[Problem Description]

Given 2 classes B and C that derive from the same class A, and class D derives from both B and C by using multiple inheritance, a problem arises -- Diamond Problem.

When we instantiate an object of class D, any calls to method definitions in class A will be ambiguous – because it’s not sure whether to call the version of the method derived from class B or class C.

E.g.
* C++
* <pre>
    class Animal // base class
    {
        int weight;

        public:
            int getWeight() { return weight;};
    };

    class Tiger : public Animal { /* ... */ };
    class Lion : public Animal { /* ... */ };					
    class Liger : public Tiger, public Lion { /* ... */ };

    int main( )
    {
        Liger lg ;

        /* COMPILE ERROR -- Diamond Problem */
        int weight = lg.getWeight();  
    }
    </pre>

* Java
  * Case 1 
  * <pre>
    interface Interface1 {
        default public void foo() { System.out.println("Interface1's foo"); }
    }
    interface Interface2 {
        default public void foo() { System.out.println("Interface2's foo"); }
    }
    public class Diamond implements Interface1, Interface2 {
        public static void main(String []args) {
            // Error:(9, 8) java: class Diamond inherits unrelated defaults for foo() from types Interface1 and Interface2
            new Diamond().foo();
        }
    }
  </pre>

  * Case 2
  * <pre>
        class BaseClass {
            public void foo() { System.out.println("BaseClass's foo"); }
        }
        interface BaseInterface {
            default public void foo() { System.out.println("BaseInterface's foo"); }
        }
        public class Diamond extends BaseClass implements BaseInterface {
            public static void main(String []args) {
                new Diamond().foo();
            }
        }
    </pre>

Solution

* C++
* <pre>
    class Tiger : virtual public Animal { /* ... */ };
    class Lion : virtual public Animal { /* ... */ };
  </pre>

  * Explanation:
    * If the inheritance from the Animal class to both the Lion class and the Tiger class is marked as virtual, then C++ will ensure that only one sub-object of the Animal class will be created for every Liger object

* Java
  * Case 1
    * Manually use the **super** keyword within the Diamond class to explicitly mention which method definition to use
    * <pre>
       public void foo() { Interface1.super.foo(); }
      </pre>

  * Case 2
    * No compiler error in this case
      * Compiler resolves to the definition in the class and the interface definition is ignored. -- "**Class Wins**" rule  

--

References:  
  
[1] http://www.programmerinterview.com/index.php/java-questions/java-diamond-problem/  
[2] http://www.programmerinterview.com/index.php/c-cplusplus/diamond-problem/  
[3] https://dzone.com/articles/dealing-with-diamond-problem-in-java  
