class Shape { 
public void draw() { 
System.out.println("Drawing a generic shape."); 
} 
public void erase() { 
System.out.println("Erasing a generic shape."); 
} 
} 
class Circle extends Shape { 
@Override 
public void draw() { 
Dept. of CSE, SAIT. Bangalore 
Page 13 
OOPS with JAVA: 1BCS302                                                                 
Academic Year: 2026-27 
System.out.println("Drawing a Circle: O"); 
} 
@Override 
public void erase() { 
System.out.println("Erasing a Circle: O"); 
} 
} 
class Triangle extends Shape { 
@Override 
public void draw() { 
System.out.println("Drawing a Triangle: /_\\"); 
} 
@Override 
public void erase() { 
System.out.println("Erasing a Triangle: /_\\"); 
} 
} 
class Square extends Shape { 
@Override 
public void draw() { 
System.out.println("Drawing a Square: []"); 
} 
@Override 
public void erase() { 
System.out.println("Erasing a Square: []"); 
} 
} 
public class ShapeDemo { 
Dept. of CSE, SAIT. Bangalore 
Page 14 
OOPS with JAVA: 1BCS302                                                                 
Academic Year: 2026-27 
public static void main(String[] args) { 
Shape[] shapes = new Shape[3]; 
shapes[0] = new Circle(); 
shapes[1] = new Triangle(); 
shapes[2] = new Square(); 
System.out.println("--- Demonstrating Runtime Polymorphism ---"); 
for (Shape s : shapes) { 
s.draw(); 
s.erase(); 
System.out.println(); 
} 
} 
} 
