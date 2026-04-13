class Student {
    String id;
    String name;
    double score;

    public Student(String id, String name, double score) {
        this.id = id;
        this.name = name;
        this.score = score;
    }
    public String toString() {
        return id + " - " + name + " - " + score;
    }
}import java.util.*;
class StudentManager {
    List<Student> list = new ArrayList<>();
    public void add(Student s) {
        list.add(s);
    }
    public void remove(String id) {
        list.removeIf(s -> s.id.equals(id));
    }
    public Student find(String id) {
        for (Student s : list) {
            if (s.id.equals(id)) return s;
        }
        return null;
    }
    public void display() {
        for (Student s : list) {
            System.out.println(s);
        }
    }
    // Quick Sort
    public void quickSort(int left, int right) {
        if (left >= right) return;
        double pivot = list.get((left + right) / 2).score;
        int i = left, j = right;
        while (i <= j) {
            while (list.get(i).score > pivot) i++;
            while (list.get(j).score < pivot) j--;
            if (i <= j) {
                swap(i, j);                i++;
                j--;
            }
        }
        quickSort(left, j);
        quickSort(i, right);
    }
    private void swap(int i, int j) {
        Student temp = list.get(i);
        list.set(i, list.get(j));
        list.set(j, temp);
    }
}public class Main {
    public static void main(String[] args) {
        StudentManager sm = new StudentManager();
        sm.add(new Student("1", "An", 8.5));
        sm.add(new Student("2", "Binh", 6.0));
        sm.add(new Student("3", "Cuong", 9.0));
        sm.add(new Student("4", "Dung", 7.5));
        System.out.println("Before sorting:");
        sm.display();
        sm.quickSort(0, sm.list.size() - 1);
        System.out.println("\nAfter sorting:");
        sm.display();
    }
}
