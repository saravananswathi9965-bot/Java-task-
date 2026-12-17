
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class AIChatbot extends JFrame {

    JTextArea chatArea;
    JTextField inputField;
    JButton sendButton;

    AIChatbot() {

        setTitle("Artificial Intelligence Chatbot");
        setSize(500, 550);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLayout(new BorderLayout());

        chatArea = new JTextArea();
        chatArea.setEditable(false);
        chatArea.setFont(new Font("Arial", Font.PLAIN, 15));

        JScrollPane scroll = new JScrollPane(chatArea);

        inputField = new JTextField();
        sendButton = new JButton("Send");

        JPanel panel = new JPanel(new BorderLayout());
        panel.add(inputField, BorderLayout.CENTER);
        panel.add(sendButton, BorderLayout.EAST);

        add(scroll, BorderLayout.CENTER);
        add(panel, BorderLayout.SOUTH);

        chatArea.append("AI Bot: Hello! Welcome to AI Chatbot.\n");
        chatArea.append("AI Bot: How can I help you?\n\n");

        sendButton.addActionListener(e -> sendMessage());

        inputField.addActionListener(e -> sendMessage());

        setVisible(true);
    }

    void sendMessage() {

        String message = inputField.getText().trim();

        if (message.isEmpty()) {
            return;
        }

        chatArea.append("You: " + message + "\n");

        String response = getResponse(message.toLowerCase());

        chatArea.append("AI Bot: " + response + "\n\n");

        inputField.setText("");
    }

    String getResponse(String msg) {

        if (msg.contains("hello") || msg.contains("hi")) {
            return "Hello! Nice to meet you.";

        } else if (msg.contains("name")) {
            return "I am your Artificial Intelligence Chatbot.";

        } else if (msg.contains("how are you")) {
            return "I am fine! Thank you for asking.";

        } else if (msg.contains("java")) {
            return "Java is an object-oriented programming language.";

        } else if (msg.contains("python")) {
            return "Python is a simple and powerful programming language.";

        } else if (msg.contains("help")) {
            return "Sure! I am here to help you.";

        } else if (msg.contains("time")) {
            return "Current time is " +
                    java.time.LocalTime.now().withNano(0);

        } else if (msg.contains("bye")) {
            return "Goodbye! Have a nice day.";

        } else if (msg.contains("thank")) {
            return "You are welcome!";

        } else {
            return "Sorry, I don't understand. Please ask another question.";
        }
    }

    public static void main(String[] args) {

        new AIChatbot();
    }
}
