# Introduction

A rectangle is a two-dimensional geometric shape that has four sides and four right angles. Its opposite sides are equal in length, and each interior angle measures 90 degrees.

The perimeter of a rectangle is the total length of its four sides. It represents the distance around the boundary of the rectangle.

In programming, we can calculate the perimeter of a rectangle by taking its length and breadth as input and applying a mathematical formula.

In this article, we will learn how to find the perimeter of a rectangle using different programming languages, including C, C++, Java, Python, C#, and PHP.

**What Is the Perimeter of a Rectangle?**

The [perimeter of a rectangle](https://www.tpointtech.com/program-to-find-the-perimeter-of-the-rectangle) is the sum of the lengths of all four sides.

A rectangle has two equal lengths and two equal breadths. Therefore, its perimeter can be calculated by adding the length and breadth and multiplying the result by 2.

**Formula:**

Perimeter of Rectangle = 2 × (Length + Breadth)

Where:

Length represents the longer side of the rectangle.

Breadth represents the shorter side of the rectangle.

Example:

Suppose a rectangle has the following dimensions:

Length = 10 cm

Breadth = 5 cm

Using the formula:

Perimeter = 2 × (Length + Breadth)

Perimeter = 2 × (10 + 5)

Perimeter = 2 × 15

Perimeter = 30 cm

Therefore, the perimeter of the rectangle is 30 cm.

Algorithm to Find the Perimeter of a Rectangle

The following algorithm explains how to calculate the perimeter of a rectangle:

Start the program.

Declare two variables named length and breadth.

Enter the length and breadth of the rectangle.

Calculate the perimeter using the formula: Perimeter = 2 × (Length + Breadth).

Display the calculated perimeter.

Stop the program.

**Program to Find the Perimeter of a Rectangle in C**

In C, we can calculate the perimeter of a rectangle using variables, arithmetic operators, and the printf() and scanf() functions.

**Example:**

#include <stdio.h>

int main()
{
    float length, breadth, perimeter;

    printf("Enter the length of rectangle: ");
    scanf("%f", &length);

    printf("Enter the breadth of rectangle: ");
    scanf("%f", &breadth);

    perimeter = 2 * (length + breadth);

    printf("Perimeter of rectangle is: %.2f", perimeter);

    return 0;
}

Output:

Enter the length of rectangle: 10
Enter the breadth of rectangle: 5
Perimeter of rectangle is: 30.00

Explanation:

float declares variables that can store decimal values.

scanf() accepts the length and breadth from the user.

The expression 2 * (length + breadth) calculates the perimeter.

printf() displays the final result.

**Program to Find the Perimeter of a Rectangle in C++**

In C++, we can use the cin and cout statements to accept dimensions and display the perimeter of a rectangle.

Example:

#include <iostream>
using namespace std;

int main()
{
    float length, breadth, perimeter;

    cout << "Enter the length of rectangle: ";
    cin >> length;

    cout << "Enter the breadth of rectangle: ";
    cin >> breadth;

    perimeter = 2 * (length + breadth);

    cout << "Perimeter of rectangle is: " << perimeter;

    return 0;
}

Output:

Enter the length of rectangle: 10
Enter the breadth of rectangle: 5
Perimeter of rectangle is: 30

Explanation:

iostream provides input and output functionality.

cin accepts the rectangle dimensions.

perimeter stores the calculated result.

cout displays the perimeter.

**Program to Find the Perimeter of a Rectangle in Java**

In Java, we can calculate the perimeter of a rectangle using the Scanner class to accept user input.

Example:

import java.util.Scanner;

public class Main
{
    public static void main(String[] args)
    {
        Scanner sc = new Scanner(System.in);

        double length, breadth, perimeter;

        System.out.print("Enter the length of rectangle: ");
        length = sc.nextDouble();

        System.out.print("Enter the breadth of rectangle: ");
        breadth = sc.nextDouble();

        perimeter = 2 * (length + breadth);

        System.out.println("Perimeter of rectangle is: " + perimeter);

        sc.close();
    }
}

Output:

Enter the length of rectangle: 10
Enter the breadth of rectangle: 5
Perimeter of rectangle is: 30.0

Explanation:

Scanner is used to accept input from the user.

nextDouble() reads decimal values.

The perimeter is calculated using the mathematical formula.

System.out.println() displays the result.

Program to Find the Perimeter of a Rectangle in Python

Python provides a simple way to calculate the perimeter of a rectangle using input() and arithmetic operators.

Example:

length = float(input("Enter the length of rectangle: "))
breadth = float(input("Enter the breadth of rectangle: "))

perimeter = 2 * (length + breadth)

print("Perimeter of rectangle is:", perimeter)

Output:

Enter the length of rectangle: 10
Enter the breadth of rectangle: 5
Perimeter of rectangle is: 30.0

Explanation:

input() accepts values from the user.

float() converts the entered values into decimal numbers.

The perimeter is calculated using the formula.

print() displays the result.

**Program to Find the Perimeter of a Rectangle in C#**

In C#, we can use the Console.ReadLine() method to accept the dimensions of a rectangle and calculate its perimeter.

Example:

using System;

class Program
{
    static void Main()
    {
        double length, breadth, perimeter;

        Console.Write("Enter the length of rectangle: ");
        length = Convert.ToDouble(Console.ReadLine());

        Console.Write("Enter the breadth of rectangle: ");
        breadth = Convert.ToDouble(Console.ReadLine());

        perimeter = 2 * (length + breadth);

        Console.WriteLine("Perimeter of rectangle is: " + perimeter);
    }
}

Output:

Enter the length of rectangle: 10
Enter the breadth of rectangle: 5
Perimeter of rectangle is: 30

Explanation:

Console.ReadLine() accepts input from the user.

Convert.ToDouble() converts the input into a numeric value.

The perimeter formula calculates the result.

Console.WriteLine() displays the perimeter.

Program to Find the Perimeter of a Rectangle in PHP

PHP can also calculate the perimeter of a rectangle using variables and arithmetic operators.

Example:

<?php

$length = 10;
$breadth = 5;

$perimeter = 2 * ($length + $breadth);

echo "Perimeter of rectangle is: " . $perimeter;

?>

Output:

Perimeter of rectangle is: 30

Explanation:

$length stores the length of the rectangle.

$breadth stores the breadth of the rectangle.

$perimeter stores the calculated perimeter.

echo displays the result.

Time and Space Complexity

The perimeter calculation requires only a fixed number of arithmetic operations, regardless of the values of length and breadth.

Time Complexity: O(1)

The program performs a constant number of operations to calculate the perimeter.

Space Complexity: O(1)

The program uses only a fixed number of variables to store the dimensions and calculated result.

**Conclusion**

Finding the perimeter of a rectangle is a simple mathematical programming problem that helps beginners understand variables, input operations, arithmetic expressions, and output statements.

The formula for calculating the perimeter is 2 × (Length + Breadth). It can be implemented easily in programming languages such as C, C++, Java, Python, C#, and PHP.

By practicing this program, beginners can improve their understanding of basic programming concepts and mathematical calculations.

For more programming examples and mathematical programs, explore the Programming Examples section on TPointTech.