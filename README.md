
package task1;

  import java.util.Scanner;

	public class IronLadyAIAssistant {

	    public static void main(String[] args) {

	        Scanner sc = new Scanner(System.in);

	        System.out.println("Welcome to Iron Lady AI Assistant");
	        System.out.println("----------------------------------");

	        // Step 1: Collect user details
	        System.out.print("Are you a Working Professional or Entrepreneur? ");
	        String profession = sc.nextLine().toLowerCase();

	        System.out.print("Do you want Career Growth or Leadership Development? ");
	        String goal = sc.nextLine().toLowerCase();

	        System.out.print("Do you have more than 5 years of experience? (yes/no): ");
	        String experience = sc.nextLine().toLowerCase();

	        // Step 2: AI-based recommendation logic
	        System.out.println("\nRecommended Solution for You:");
	        System.out.println("----------------------------------");

	        if (profession.contains("professional") && goal.contains("career")) {
	            System.out.println("✔ Career Acceleration Program");
	            System.out.println("Helps you grow faster in your corporate career.");
	        } 
	        else if (profession.contains("professional") && goal.contains("leadership")) {
	            System.out.println("✔ Women Leadership Development Program");
	            System.out.println("Designed to build executive presence and leadership skills.");
	        } 
	        else if (profession.contains("entrepreneur")) {
	            System.out.println("✔ Entrepreneur Leadership & Growth Program");
	            System.out.println("Supports business growth, strategy, and confidence.");
	        } 
	        else {
	            System.out.println("✔ General Mentorship & Coaching Program");
	            System.out.println("Personalized guidance for your career journey.");
	        }

	        // Step 3: Experience-based suggestion
	        if (experience.equals("yes")) {
	            System.out.println("Bonus: You are eligible for Advanced Leadership Masterclasses.");
	        } else {
	            System.out.println("Bonus: You can start with Foundation Leadership Workshops.");
	        }

	        System.out.println("\nThank you for choosing Iron Lady!");
	        sc.close();
	    }
	}
