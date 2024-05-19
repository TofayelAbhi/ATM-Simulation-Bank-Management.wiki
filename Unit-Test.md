# **FEST- Swing Testing**

[Java Unit Test Module](https://code.google.com/archive/p/fest/)

# **Overview**

Fest Swing is a library for functional GUI testing of Swing applications. It provides a rich set of assertions and a fluent interface for writing tests, making it easy to simulate user interactions and verify UI states.

# **Test Fixture**

Setup and teardown code to prepare the GUI for testing and clean up afterward.

# **Test Case**

A single test that checks for a specific behavior in the GUI.

# **Test Suite** 

A collection of test cases that can be run together.

# **Test Runner**

The component that runs the tests and reports the results.

# **Basic Example**

Here's a simple example of how to write Fest Swing tests in Java. Assume we are testing a simple calculator GUI.

**Calculator GUI (for context)**

import javax.swing.*;

import java.awt.event.ActionEvent;

import java.awt.event.ActionListener;

public class Calculator {

    private JFrame frame;

    private JTextField textField;

    private JButton addButton;

    private JButton subtractButton;

    private JButton multiplyButton;

    private JButton divideButton;

    private JLabel resultLabel;

  public Calculator() {

        frame = new JFrame("Calculator");

        textField = new JTextField(10);

        addButton = new JButton("Add");

        subtractButton = new JButton("Subtract");

        multiplyButton = new JButton("Multiply");

        divideButton = new JButton("Divide");

        resultLabel = new JLabel("Result:");

        addButton.addActionListener(new ActionListener() {

            @Override

            public void actionPerformed(ActionEvent e) {

                // Add functionality

            }

        });

        // Similar setup for other buttons...

        JPanel panel = new JPanel();

        panel.add(textField);

        panel.add(addButton);

        panel.add(subtractButton);

        panel.add(multiplyButton);

        panel.add(divideButton);

        panel.add(resultLabel);

        frame.add(panel);

        frame.pack();

        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        frame.setVisible(true);

    }

public static void main(String[] args) {

        SwingUtilities.invokeLater(() -> new Calculator()); }}

# **FEST Swing Test Class**

import org.fest.swing.fixture.FrameFixture;

import org.junit.After;

import org.junit.Before;

import org.junit.Test;

import static org.fest.assertions.Assertions.assertThat;

public class CalculatorTest {

    private FrameFixture window;

    @Before

    public void setUp() {

        Calculator calculator = new Calculator();

        window = new FrameFixture(calculator.frame);

        window.show(); // shows the frame to test

    }

    @After

    public void tearDown() {

        window.cleanUp();

    }

    @Test

    public void testAdd() {

        window.textBox().enterText("10");

        window.button("Add").click();

        assertThat(window.label("Result:").text()).isEqualTo("Result: 10");   }

    @Test

    public void testSubtract() {

        window.textBox().enterText("10");

        window.button("Subtract").click();

        assertThat(window.label("Result:").text()).isEqualTo("Result: -10");   }

    @Test

    public void testMultiply() {

        window.textBox().enterText("10");

        window.button("Multiply").click();

        assertThat(window.label("Result:").text()).isEqualTo("Result: 100")  }

    @Test

    public void testDivide() {

        window.textBox().enterText("10");

        window.button("Divide").click();

        assertThat(window.label("Result:").text()).isEqualTo("Result: 1");    }}

# **Steps to Create and Run Fest Swing Tests:**

1. Import Fest Swing and JUnit Libraries:

   Ensure that Fest Swing and JUnit are included in your project's dependencies.

2. Create the Test Class:

   Define a test class that sets up the GUI environment and tears it down after each test.

3. Write Test Cases:

·         For each method you want to test, write a test case method.

·         Use Fest Swing's fluent interface to simulate user interactions and make assertions about the GUI state.

4. Run the Tests:

   Use a test runner (like the one in your IDE or a build tool like Maven/Gradle) to execute the test class.

# **Summary**

Fest Swing makes it straightforward to write tests for Swing applications by providing a rich set of tools for simulating user interactions and verifying GUI states.