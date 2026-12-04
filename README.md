# Ex.No.3-Scenario-Based Report Development Utilizing Diverse Prompting Techniques for the  following Prompt Engineering types with examples - Straightforward Prompts - Tabular Format Prompting - Missing Word Prompting - Preceding Question Prompting.

### DATE:04/12/2026                                                                            
### REGISTER NUMBER : 212225220063
### Aim: To write the prompts for these following prompt types and evaluate that using any one method 1. Straightforward Prompts, 2. Tabular Format Prompting 3.Preceding Question Prompting and 4. Missing Word Prompting

### Explanation - Any one use case from Unit 5 and generate the report for that with the unit 2 Prompt type
Procedure:
1.	Straightforward Prompts:
    - •	"Define photosynthesis in one sentence."
    - 	"List three advantages of electric vehicles."

 3.	Tabular Format Prompting:
     •	"Compare and contrast AC and DC current in a table."
     •	"Provide a table listing five programming languages, their paradigms, and one use case each."
3. Preceding Question Prompting:
    •	"Why is climate change a global concern? Explain how greenhouse gases contribute to global warming."
    •	"How do vaccines work? Describe the process of immunization in simple terms."
4. Missing Word Prompting:
   •	"The capital of France is ____."
  •	"In photosynthesis, plants absorb sunlight to produce ____."

###PROMPT ENGINEERING:
Prompt Engineering is the process of designing clear and effective instructions (prompts) to obtain accurate and relevant responses from Artificial Intelligence tools.
Different prompting techniques help users communicate with AI more effectively. They improve the quality, structure and relevance of AI-generated responses.
In this experiment, four prompt engineering techniques are studied and implemented using an AI-powered customer support chatbot scenario.

###TYPES OF PROMPT ENGINEERING TECHNIQUES:

STRAIGHTFORWARD PROMPTING:

Definition:
Straightforward Prompting is a technique in which the user provides a direct, clear and simple instruction to the AI without unnecessary details or complicated explanations.
How it works:
1.	The user provides a direct instruction or question.
2.	The AI identifies the main task.
3.	The AI processes the instruction.
4.	The AI generates a relevant response.
Example:
Practical Implementation – Customer Support Chatbot

Prompt:
Design an AI-powered customer support chatbot that helps customers with product troubleshooting, order tracking and general inquiries.
The chatbot should understand customer questions and provide accurate, clear and friendly responses. It should guide customers step by step to resolve their issues and provide human support when necessary.

Expected Output:

Chat GPT:
The AI generates a customer support chatbot that can assist customers with different types of queries.
Sample Chatbot Interaction:
•	Customer: My order has not been delivered yet. Can you help me?
•	Chatbot: Of course! Please share your order ID so I can help you check the delivery status.
•	Customer: My product is not working.
•	Chatbot: I'm sorry you're facing this issue. Please check the power connection and try restarting the product. If the problem continues, I can help you contact technical support.

Gemini:
Customer: My laptop is not turning on.
Chatbot: I'm sorry you're facing this issue. Please check whether your laptop is properly connected to the charger. Try restarting it after a few minutes. If the problem continues, I can guide you to technical support.
Customer: Where is my order?
Chatbot: I'd be happy to help! Please provide your order ID so I can check the delivery status.

Observation:
Straightforward Prompting generates direct and simple responses. It is useful for designing a chatbot with clear instructions and basic customer support functions.

Tabular Format Prompting
Definition:
Tabular Format Prompting is a technique in which the user instructs the AI to organize information in a table containing rows and columns. It helps present information in a structured and easy-to-understand format.
How it works:
1.	The user provides a task or question.
2.	The user specifies the required table format and column headings.
3.	The AI processes the given information.
4.	The AI organizes the response into a table.
Example:
Practical Implementation – Customer Support Chatbot

Prompt:
Design an AI-powered customer support chatbot for product troubleshooting, order tracking and general inquiries.
Present the chatbot's responses in a table with the following columns:
1.	Customer Query
2.	Query Category
3.	Chatbot Response
4.	Suggested Solution
Include at least five sample customer queries covering all three categories. Ensure that the responses are accurate, simple and user-friendly.

Expected Output:

Chat GPT:
The AI generates a structured table containing customer queries, their categories, chatbot responses and suggested solutions.
Sample Output:
Customer Query	Category	Chatbot Response	Suggested Solution
My laptop is not turning on.	Troubleshooting	Please check the power connection.	Restart the device.
Where is my order?	Order Tracking	Please provide your order ID.	Check delivery status.
Can I return my product?	General Inquiry	Yes, returns may be available based on the return policy.	Check return eligibility.
My headphones have no sound.	Troubleshooting	Check the volume and Bluetooth connection.	Reconnect the device.
How can I get a refund?	General Inquiry	Refunds depend on the applicable policy.	Submit a refund request.

Gemini:
Customer Query	Type	AI Assistant Action	Resolution
I forgot my order number.	Order Tracking	Requests registered email or phone details.	Helps retrieve order information through the verified account.
The product stopped working suddenly.	Troubleshooting	Asks about the product and its symptoms.	Provides suitable troubleshooting instructions.
Is cash on delivery available?	General Inquiry	Checks the available payment options.	Explains the payment methods supported by the store.
I received the wrong item.	General Inquiry	Requests order details and product information.	Guides the customer through the replacement process.
When will my refund arrive?	General Inquiry	Checks refund status using order details.	Provides the available refund status and expected timeline.

Observation:
Tabular Format Prompting organizes information clearly. It makes customer queries and their solutions easier to understand and compare.

MISSING WORD PROMPTING

Definition:
Missing Word Prompting is a technique in which the user provides a sentence or statement containing one or more blank spaces. The AI identifies suitable words or phrases to complete the sentence based on the given context.
How it works:
1.	The user provides an incomplete sentence.
2.	The AI analyses the surrounding words and context.
3.	The AI identifies suitable missing words.
4.	The AI completes the sentence with relevant information.
Example:

Prompt:
Complete the following customer support chatbot responses by filling in the missing information based on the context.
1.	If a customer wants to track an order, the chatbot should ask for the ______.
2.	If a product is not working properly, the chatbot should provide ______ steps.
3.	If a customer has a general inquiry, the chatbot should provide ______ information.
4.	If the customer's issue cannot be resolved, the chatbot should connect them to ______.
Fill in all the blanks with suitable words or phrases and present the completed sentences in a numbered list.

Expected Output:

Chat GPT:
1. If a customer wants to track an order, the chatbot should ask for the order ID.
2. If a product is not working properly, the chatbot should provide troubleshooting steps.
3. If a customer has a general inquiry, the chatbot should provide relevant information.
4. If the customer's issue cannot be resolved, the chatbot should connect them to human customer support.

Gemini:
1. If a customer wants to track an order, the chatbot should ask for the tracking number.
2. If a product is not working properly, the chatbot should provide technical assistance steps.
3. If a customer has a general inquiry, the chatbot should provide appropriate information.
4. If the customer's issue cannot be resolved, the chatbot should connect them to a customer service representative.

Observation:
Missing Word Prompting helps AI understand context and complete incomplete statements. It is useful for generating standard responses and completing customer support information.

PRECEDING QUESTION PROMPTING

Definition:
Preceding Question Prompting is a technique in which a related question is provided before the main question. The initial question establishes context and guides the AI to generate a more relevant and focused response to the main question.
How it works:
1.	The user provides an initial question related to the topic.
2.	The AI uses the initial question to understand the context.
3.	The user provides the main question.
4.	The AI generates a response using the context established by the preceding question.
Example:
Practical Implementation – Customer Support Chatbot

Prompt:
What are the common problems customers face while purchasing products online, such as delayed delivery, damaged products and order tracking issues?
Based on the above question, design an AI-powered customer support chatbot that assists customers with product troubleshooting, order tracking and general inquiries.
Explain how the chatbot should respond to each type of customer problem in a clear, friendly and helpful manner. Include sample customer queries and chatbot responses.

Expected Output:

Chat GPT:
The AI generates a customer support chatbot based on common online shopping problems.
Sample Output:
Customer Problem	Chatbot Response
Delayed Delivery	Please share your order ID so I can help you check the latest delivery status.
Damaged Product	I'm sorry for the inconvenience. Please share a picture of the damaged product so we can guide you through the return or replacement process.
Order Tracking	Please enter your order ID to check the current status of your order.
Product Not Working	Please follow the basic troubleshooting steps. If the issue continues, I can connect you with technical support.

Gemini:
Problem	Chatbot's Suggested Action
Delivery Delay	Collects the tracking ID and guides the customer to the latest shipment information.
Defective Product	Explains the steps for reporting the defect and requesting a replacement.
Missing Order Updates	Requests order details and guides the customer through order tracking.
Payment Confusion	Explains available payment options and basic transaction procedures.
Product Usage Issues	Provides instructions and frequently asked questions related to the product.
	
Observation:
Preceding Question Prompting provides background information before asking the main question. It helps AI generate more contextual and relevant responses.
Evaluation of AI Tools
Evaluation Criteria	ChatGPT	Google Gemini
Clarity	Clear and simple explanations	Clear explanations with additional details
Accuracy	Provides relevant answers based on the prompt	Provides relevant answers based on the prompt
Formatting	Uses structured headings and tables	Uses organized tables and separate sections
Creativity	Provides practical chatbot examples	Provides varied customer scenarios
Relevance	Follows the given instructions	Follows the given instructions
User-friendliness	Uses conversational and simple language	Uses helpful and descriptive language


### Conclusion 
Thus, the four advanced prompt engineering techniques – Straightforward Prompting, Tabular Format Prompting, Missing Word Prompting and Preceding Question Prompting – were successfully studied and implemented using an AI-powered customer support chatbot scenario.
The outputs generated by ChatGPT and Google Gemini were compared based on clarity, accuracy, relevance, formatting and user-friendliness. The experiment helped understand how different prompting techniques influence AI-generated responses and improve the effectiveness of AI communication.


Result: The various types of Prompts are executed successfully with generated the report.




# Result: Thus the Prompts were exected succcessfully.

