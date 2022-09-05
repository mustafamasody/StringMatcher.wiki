Welcome to the StringMatcher wiki!

This is a sophisticated algorithm that utilizes difflib. This project is used to aid in creating a multitude of different programs, ranging from an AI-Chatbot, to a filtering system.

Example: 
`list = ["Hello there, {name} how are you doing today?"] # This is a list of set messages to loop through

text_todo = "Hello there, Mustafa how are you doing today?" # This is our text that we will input

# First parameter: The text to work with
# Second parameter: The list of predefined messages
# Third parameter: The placeholder key-name, DO NOT ENTER {} in these! It automatically assumes
# there are curly brackets!
strd = retrieve_placeholder(text_todo, list, "name") 
print("Input: " + text_todo)
print("key: " + strd)`

# So basically we are able to extract a SPECIFIC keyword from a string, even if it is a placeholder.

OUTPUT:
`Input: Hello there, Mustafa how are you doing today?
key: mustafa`

EXAMPLE 2:

`
lis = ["What price is {stock} like today?"]

text_todo = "What price is MSFT like today?"
strd = retrieve_placeholder(text_todo, lis, "stock")
print("Input: " + text_todo)
print("key: " + strd)
`

Output:
`
Input: What price is MSFT like today?
key: msft
`