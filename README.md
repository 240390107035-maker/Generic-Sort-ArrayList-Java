// Vedika Patel - 240390107035

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class GenericSortDemo {

    // Generic method to sort list
    public static <T extends Comparable<T>> void sortList(List<T> list) {
        Collections.sort(list);
    }

    public static void main(String[] args) {

        // Integer list
        ArrayList<Integer> numbers = new ArrayList<>();
        numbers.add(50);
        numbers.add(10);
        numbers.add(30);
        numbers.add(20);

        System.out.println("Before Sorting Numbers: " + numbers);
        sortList(numbers);
        System.out.println("After Sorting Numbers: " + numbers);

        System.out.println();

        // String list
        ArrayList<String> names = new ArrayList<>();
        names.add("Vedika");
        names.add("Rahul");
        names.add("Amit");
        names.add("Priya");

        System.out.println("Before Sorting Names: " + names);
        sortList(names);
        System.out.println("After Sorting Names: " + names);
    }
}
