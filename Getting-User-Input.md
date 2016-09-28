```java
import java.util.Scanner;
 
public class UserInput {
public static void main (String[] args) {

// create a scanner
Scanner keyboard = new Scanner(System.in);
```

```java
    import java.util.Scanner;
    
    public class UserInput {
      public static void main (String[] args) {
    
      // create a scanner
      Scanner keyboard = new Scanner(System.in);

      // ask for an integer and assign it to x
      System.out.print("Enter an integer: ");
      int x = keyboard.nextInt();

      // ask for a double and assign it to y
      System.out.print("Enter a double: ");
      double d = keyboard.nextDouble();

      // ask for a string and assign it to z
      System.out.print("Enter a string: ");
      String s = keyboard.nextLine();

      }
    }
```