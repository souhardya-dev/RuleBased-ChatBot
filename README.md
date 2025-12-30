# RuleBased-ChatBot
To ask this chatbot any question
This Rule-Based AI Chatbot is a console-based Python application that interacts with users by responding to predefined questions using simple artificial intelligence logic. The chatbot uses rule matching to understand user input and provide appropriate responses.

The program also includes time-based greetings, making the interaction more personalized and user-friendly.

⚙️ Working of the Chatbot
1. User Introduction & Greeting

The chatbot asks for the user’s name.

It checks the current system time using the datetime module.

Based on the current hour, it greets the user with:

Good Morning

Good Afternoon

Good Evening

Good Night

2. Rule-Based Response System

The chatbot stores predefined questions and answers in a dictionary called responses.

Each key represents a possible user query.

Each value represents the chatbot’s reply.

Example:

"hello" → "Hi, welcome. How can I help you?"

3. Response Matching Logic

User input is converted to lowercase.

The chatbot checks if any predefined keyword exists inside the user’s question.

If a match is found, the corresponding response is returned.

If no match is found, a default learning response is shown.

4. Continuous Interaction

The chatbot runs inside a while True loop.

It keeps answering questions until the user types "bye".

When "bye" is detected, the chatbot exits politely.

🧠 Key Concepts Used

Rule-based Artificial Intelligence

Dictionary (Key–Value Pair)

Functions

Loops

Conditional Statements

String Manipulation

Datetime Module

✅ Features of the Chatbot

Personalized greeting using user name

Time-based intelligent greeting

Predefined intelligent responses

Continuous conversation support

Clean and beginner-friendly logic

🏁 Conclusion

This Rule-Based AI Chatbot demonstrates how basic artificial intelligence concepts can be implemented using Python. Although it does not learn dynamically, it effectively simulates human-like conversation using predefined rules. It is suitable for beginner AI projects and can be extended using machine learning or NLP techniques in the future.
