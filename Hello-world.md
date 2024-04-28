examples of a hello world program in example.gold

single-line:

    program start sysout << "Hello,\_world" ; end

multi-line:

    program start
    sysout << "Hello,\_world" ;
    end

java result:

    import java.util.Scanner;
    import java.io.File;
    import java.io.FileWriter;
    public class example{
      public static main(String[] args){
        System.out.print("Hello, world");
      }
    }

fortran result:

    program example
      write(*,*) "Hello, world"
    end program example

c++ result:

    #include <iostream>
    #include <fstream>
    #include <string>
    int main(){
      cout << "Hello, world";
      return 0;
    }