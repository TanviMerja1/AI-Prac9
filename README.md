# AI-Prac9
 Basic Chatboat Development- Lab 1


import datetime

print("###################################")
print(" Simple Python Chatbot ")
print("###################################")

# Chatbot introduction
bot_name = "AI Assistant"

print("Hello! I am ", bot_name)
print("Type 'bye' to end the conversation.\n")

# Continuous Conversation
while True:

    user_input = input("You: ").lower()

    # Greetings
    if user_input == "hello" or user_input == "hi" or user_input == "hey":
        print("Bot: Hello! How can I assist you today?")

    # Asking chatbot name
    elif "your name" in user_input:
        print("Bot: My name is ", bot_name)

    # Asking about chatbot
    elif "how are you" in user_input:
        print("Bot: I am fine. Thank you!")

    # Current Time
    elif "time" in user_input:
        current_time = datetime.datetime.now().strftime("%H:%M:%S")
        print("Bot: Current Time is ", current_time)

    # Date
    elif "date" in user_input:
        current_date = datetime.datetime.now().strftime("%d-%m-%Y")
        print("Bot: Today's Date is ", current_date)

    # Course Information
    elif "python" in user_input:
        print("Bot: Python is a popular programming language.")

    elif "machine learning" in user_input:
        print("Bot: Machine Learning enables computers to learn from data.")

    # Thank you
    elif "thank you" in user_input:
        print("Bot: You're welcome! If you have more questions, feel free to ask.")

    # Exit Condition
    elif user_input == "bye":
        print("Bot: Goodbye! Have a great day.")
        break

    # Default response
    else:
        print("Bot: Sorry, I don't understand that question.")
