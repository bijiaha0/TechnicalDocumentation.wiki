```
if(obj instanceof Object){

}
```
## Reflection:Class
```
Class clz = p.getClass();
Class clz = "hello".getClass();
Class clz = int.class;
Class clz = Player.class;
Class clz = Long.type;
Class clz = Integer.type;
Class clz = Class.forName("com.bittiger.Employee");
Class clz = Class.forName("[I");

Class clz = Class.forName("com.bittiger.Warriors");
Player p = (Player)clz.newInstance();
p.walk();

```
## Reflection:Method
```
Method[] mtds = clz.getDeclareMethods();
for(Method med:mtds){
    mtd.invoke(p);
}
```

## Reflection:others
```
Constructor[] cons = clz.getConstructors();
Class clz = Class.forName("com.bittiger.Warriors");
Field f = clz.getField("x");
f.getType();         //class
f.getGenericType();  // int

public class Person {
    String name;
    List<Person> children;
    public static void main(String[] args) {
        for (Field field : Person.class.getDeclaredFields()) {
            System.out.format("Type: %s%n", field.getType());
            System.out.format("GenericType: %s%n", field.getGenericType());
        }
    }
}

```
