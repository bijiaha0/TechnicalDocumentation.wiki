```
public class Box{
    private Integer elem;
    public void set(Integer a){
        elem = a;
    }
    public Integer get(){
        return elem;
    }
}

public class Box{
    private String elem;
    public void set(String a){
        elem = a;
    }
    public String get(){
        return elem;
    }
}


public class Box<T>{
    private T elem;
    public void set(T a){
        elem = a;
    }
    public T get(){
        return elem;
    }
}
 
Box<String> b = new Box<>();
b.set("Hello");


class Box<T object,K object2,Y object3>{
    

}

class Person<T> implements Comparable<T>{
      public int compareTo(T other){
      }
}

public class Util{
    public static <T>boolean combine(T p1,T p2){

    }

}

Util.<String>combine("hello","world");

Util.combine("hello","world");
Util.combine(100,200);

## 规定上界
public class Box<T extends Number>{
     private T t;
     public void set(T t){this.t = t;}
     public T get(){return t;}
}
## 规定下界
public class Box<T super SportCar>{
    private T t;
    public void set(T t){this.t = t;}
    public T get(){return t;}
}

## 问好的作用范围是在List上的
public static void addNumbers(List<Integer> list){
    for(int i=1;i<=10;i++){
         list.add(i);
    }
}

public static void addNumbers(List<? extends Number> list){
    for(int i=1;i<=10;i++){
         list.add(i);
    }
}


public static void addNumbers(List<Integer> list){}
public static <T>void addNumbers(List<T> list){}
public static void addNumbers(List<? entends Number> list){}


```