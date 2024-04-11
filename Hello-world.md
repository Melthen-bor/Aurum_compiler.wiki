examples of a hello world program in example.gold

single-line:

    class start function void main String[]\_args start sysout << "Hello\_world" ; end end
multi-line:

    class start
    function void main String[]\_args start
    sysout << "Hello\_world" ;
    end
    end

java result:

    import java.util.Scanner;
    import java.io.File;
    import java.io.FileWriter;
    public class example{
      public static main(String[] args){
        System.out.print("Hello world");
      }
    }