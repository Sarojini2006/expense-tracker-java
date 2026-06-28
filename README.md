# expense-tracker-java
Personal Expense Tracker is a simple Java-based web application that helps users manage daily expenses. Users can add, view, and delete expense records. Built using Java Servlets, HTML, and CSS, this project demonstrates OOP concepts, form handling, and basic web application development.
import java.util.ArrayList;
import java.util.Scanner;

class Expense {
    String category;
    double amount;

    Expense(String category, double amount) {
        this.category = category;
        this.amount = amount;
    }
}

public class ExpenseTracker {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        ArrayList<Expense> expenses = new ArrayList<>();

        int choice;

        do {
            System.out.println("\n===== Expense Tracker =====");
            System.out.println("1. Add Expense");
            System.out.println("2. View Expenses");
            System.out.println("3. Total Expense");
            System.out.println("4. Exit");
            System.out.print("Enter your choice: ");
            choice = sc.nextInt();
            sc.nextLine();

            switch(choice) {

                case 1:
                    System.out.print("Enter Category: ");
                    String category = sc.nextLine();

                    System.out.print("Enter Amount: ");
                    double amount = sc.nextDouble();

                    expenses.add(new Expense(category, amount));
                    System.out.println("Expense Added Successfully!");
                    break;

                case 2:
                    System.out.println("\n--- Expense List ---");
                    if(expenses.isEmpty()) {
                        System.out.println("No Expenses Found.");
                    } else {
                        for(Expense e : expenses) {
                            System.out.println("Category: " + e.category +
                                               " | Amount: ₹" + e.amount);
                        }
                    }
                    break;

                case 3:
                    double total = 0;
                    for(Expense e : expenses) {
                        total += e.amount;
                    }
                    System.out.println("Total Expense = ₹" + total);
                    break;

                case 4:
                    System.out.println("Thank You!");
                    break;

                default:
                    System.out.println("Invalid Choice!");
            }

        } while(choice != 4);

        sc.close();
    }
}
