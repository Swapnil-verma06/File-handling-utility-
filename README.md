# File-handling-utility-
// Project: File Handling Utility
// Internship: CODTECH
// Task: 1 - File Handling Utility
// Author: [Your Name]
// Description:
// This is a simple Java program for file handling.
// It can create, read, write, and modify (append) text files.

import java.io.*;
import java.util.Scanner;

public class FileHandlingUtility {

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int choice;

        System.out.println("=== FILE HANDLING UTILITY ===");

        // Menu runs in loop until user exits
        while (true) {
            System.out.println("\n1. Create File");
            System.out.println("2. Write to File");
            System.out.println("3. Read File");
            System.out.println("4. Append to File");
            System.out.println("5. Exit");
            System.out.print("Enter your choice: ");
            choice = sc.nextInt();
            sc.nextLine(); // to consume newline

            switch (choice) {
                case 1:
                    createFile(sc);
                    break;
                case 2:
                    writeFile(sc);
                    break;
                case 3:
                    readFile(sc);
                    break;
                case 4:
                    appendFile(sc);
                    break;
                case 5:
                    System.out.println("Exiting program... Thank you!");
                    sc.close();
                    return;
                default:
                    System.out.println("Invalid choice! Try again.");
            }
        }
    }

    // Function to create a file
    public static void createFile(Scanner sc) {
        System.out.print("Enter file name (with .txt): ");
        String fileName = sc.nextLine();

        try {
            File file = new File(fileName);
            if (file.createNewFile()) {
                System.out.println("File created: " + file.getName());
            } else {
                System.out.println("File already exists.");
            }
        } catch (IOException e) {
            System.out.println("Error creating file!");
        }
    }

    // Function to write in a file
    public static void writeFile(Scanner sc) {
        System.out.print("Enter file name to write: ");
        String fileName = sc.nextLine();

        try {
            FileWriter writer = new FileWriter(fileName);
            System.out.println("Enter text (type 'exit' to stop):");
            String line;
            while (!(line = sc.nextLine()).equalsIgnoreCase("exit")) {
                writer.write(line + "\n");
            }
            writer.close();
            System.out.println("Data written successfully!");
        } catch (IOException e) {
            System.out.println("Error writing to file!");
        }
    }

    // Function to read a file
    public static void readFile(Scanner sc) {
        System.out.print("Enter file name to read: ");
        String fileName = sc.nextLine();

        try {
            BufferedReader reader = new BufferedReader(new FileReader(fileName));
            String line;
            System.out.println("\n--- File Content ---");
            while ((line = reader.readLine()) != null) {
                System.out.println(line);
            }
            reader.close();
        } catch (FileNotFoundException e) {
            System.out.println("File not found!");
        } catch (IOException e) {
            System.out.println("Error reading file!");
        }
    }

    // Function to append text to an existing file
    public static void appendFile(Scanner sc) {
        System.out.print("Enter file name to append: ");
        String fileName = sc.nextLine();

        try {
            FileWriter writer = new FileWriter(fileName, true); // true = append mode
            System.out.println("Enter text to append (type 'exit' to stop):");
            String line;
            while (!(line = sc.nextLine()).equalsIgnoreCase("exit")) {
                writer.write(line + "\n");
            }
            writer.close();
            System.out.println("Data appended successfully!");
        } catch (IOException e) {
            System.out.println("Error appending to file!");
        }
    }
}
