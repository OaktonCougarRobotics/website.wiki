Here is the output from ChatGPT https://chat.openai.com/chat in response to this prompt: "write a chatbot in javascript about robots"

Here is an example of a basic chatbot in JavaScript that can answer questions about robots:
```
// The list of possible responses for the chatbot
const responses = {
  "what is a robot": "A robot is a machine that can be programmed to perform tasks autonomously.",
  "what can robots do": "Robots can do a wide variety of tasks, such as assembling products, cleaning, and performing medical procedures.",
  "can robots think": "Some robots, such as those using artificial intelligence, can simulate thinking and make decisions. However, they are not truly capable of thinking like a human does.",
  "default": "I'm sorry, I didn't understand your question. Could you please rephrase it?"
};

// The function that handles the user's input and provides a response
function chatbot(input) {
  input = input.toLowerCase();

  // Check if the input matches any of the predefined responses
  for (const key in responses) {
    if (input.includes(key)) {
      return responses[key];
    }
  }

  // If no match is found, return the default response
  return responses.default;
}

// Test the chatbot
console.log(chatbot("What is a robot?")); // Output: "A robot is a machine that can be programmed to perform tasks autonomously."
console.log(chatbot("Can robots think?")); // Output: "Some robots, such as those using artificial intelligence, can simulate thinking and make decisions. However, they are not truly capable of thinking like a human does."
console.log(chatbot("Hello robot")); // Output: "I'm sorry, I didn't understand your question. Could you please rephrase it?"

```
This is a basic example of a chatbot, you can improve it by adding more responses and using natural language processing(NLP) libraries to better understand the user's input. Additionally, you can also use an existing chatbot framework, like Dialogflow or Botpress, which provide more advanced features and can help you to build a more sophisticated chatbot.