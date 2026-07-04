#include <iostream>
#include <string>
#include <algorithm>

using namespace std;

// Function to convert string to lowercase
string toLower(string str) {
    transform(str.begin(), str.end(), str.begin(), ::tolower);
    return str;
}

int main() {
    string userInput;

    cout << "=========================================\n";
    cout << "🤖 Welcome to the Rule-Based AI Chatbot!\n";
    cout << "Type 'bye', 'exit', or 'quit' to end the chat.\n";
    cout << "=========================================\n";

    while (true) {
        cout << "\nYou: ";
        getline(cin, userInput);

        userInput = toLower(userInput);

        // Exit condition
        if (userInput == "bye" || userInput == "exit" || userInput == "quit") {
            cout << "Bot: Goodbye! Have a wonderful day!" << endl;
            break;
        }

        // Rule-based responses
        if (userInput == "hello" || userInput == "hi" || userInput == "hey") {
            cout << "Bot: Hello! How can I help you today?" << endl;
        }
        else if (userInput == "how are you") {
            cout << "Bot: I am doing great! Thanks for asking." << endl;
        }
        else if (userInput == "what is your name" || userInput == "your name") {
            cout << "Bot: My name is RuleBot." << endl;
        }
        else if (userInput == "who are you") {
            cout << "Bot: I am a simple Rule-Based AI Chatbot." << endl;
        }
        else if (userInput == "what can you do") {
            cout << "Bot: I can answer simple predefined questions." << endl;
        }
        else if (userInput == "help") {
            cout << "Bot: You can greet me, ask my name, ask how I am, or say goodbye." << endl;
        }
        else if (userInput == "thank you" || userInput == "thanks") {
            cout << "Bot: You're welcome!" << endl;
        }
        else {
            cout << "Bot: Sorry, I don't understand that. Please try another question." << endl;
        }
    }

    return 0;
}vv# Decode-lab-project-1
