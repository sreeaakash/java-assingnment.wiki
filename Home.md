1. program to calculate the volume 



package box1;
public class box1 {
static class box
{
    double h;
    double w;
    double d;
    double vol;
}
 public static void main(String[] args) {
        box obj1 = new box();
        obj1.d=10;
        obj1.w=30;
        obj1.h=20;
        double vol=obj1.d*obj1.w*obj1.h;
        System.out.println("volume"+vol);
    }
    
}

output:
 volume 6000




2. program to calculate the volume by using method 




package volume2;
class box
{
    double h;
    double w;
    double d;
    double vol;
}
public class Volume2 {
public static void main(String[] args)
{
        // TODO code application logic here
        box obj=new box();
        obj.h=10;
        obj.w=20;
        obj.d=30;
        box obj1=new box();
        obj1.vol=calvol(obj.h,obj.w,obj.d,obj1.vol);
        System.out.println("volume is"+obj1.vol);
        }
     static double calvol(double h,double w, double d,double vol){
         vol= h*w*d;
         return vol;
    }
}

output:
volume is 6000

3.program to perform function of calculator using methods 



package calculator1;

import java.util.Scanner;


class arithmetic
{
      
public int add(int a, int b)
{
    
    
     return a+b;
}
public int sub(int a, int b)
{
    
    
     return a-b;
}
public int multi(int a, int b)
{
    
    
     return a*b;
}
public int div(int a, int b)
{
    
    
     return a/b;
}
}     
public class Calculator1 {

    /**
     * @param args the command line arguments
     */

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // TODO code application logic here
        arithmetic obj1=new arithmetic();
        int a,b;
        Scanner obj=new Scanner(System.in);
        a=obj.nextInt();
        b=obj.nextInt();
        int c=obj1.add(a,b);
        System.out.println("addition value is"+c);
        int d=obj1.sub(a,b);
        System.out.println("subtraction value is"+d);
        int e=obj1.multi(a,b);
        System.out.println("multiplication value is"+e);
        int f=obj1.div(a,b);
        System.out.println("division value is"+f);
        
        
        
        
       }


}

output:

10
20
addition value is 30
subtraction value is -10
multiplication value is 200
division value 0



     
    
