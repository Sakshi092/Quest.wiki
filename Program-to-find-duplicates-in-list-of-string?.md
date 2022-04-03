import java.util.*;
import java.util.stream.Collectors;
import java.util.function.Function;
public class Main
{
	public static void main(String[] args) {
		System.out.println("Hello World");
		 List<String> list = new ArrayList<String>();
         list.add("sakshi");
         list.add("bbbb");
    list.add("cccc");
    list.add("dddd");
    list.add("bbbb");
    list.add("cccc");
    list.add("sakshi");
    list.add("aaaa");
    list.add("aaaa");
    Map<String, Long> counter = list.stream()
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
System.out.println(counter);
	}
}