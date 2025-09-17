# **Real-time PII Defense**



## **Storyline:** The Echo of a Breach



Flixkart, a leading e-commerce platform, has recently undergone a security audit. While our primary data repositories are fortified, a significant vulnerability has been identified: a potential data leakage through unmonitored assets.



A recent fraud incident, where a customer's personal details (name and address) were used to create a fraudulent order, traced back to logs from an external API integration. These logs were passing through a network ingress layer and were not being adequately sanitized. This PII leak led to a series of telephonic frauds where customers were scammed into giving away OTPs, resulting in unauthorized orders and refund scams. Furthermore, unmonitored endpoints were found to be storing PII in plain text, and some PII was even being rendered in internal web applications, creating further security risks.



Your mission is to join "**Project Guardian 2.0**" and develop a solution to plug this security gap. You must create a system that can accurately identify and redact PII from data streams without introducing significant latency. The ultimate goal is to prevent similar PII-related frauds from happening in the future.



###### **Part 1: The Challenge (2 Hours)**

Your task is to provide two key deliverables:

###### 

###### **1. Code a PII Detector \& Redactor (Python is preferred)**

Write a program that takes a CSV file as input.

The program must iterate through each record and identify if it contains PII based on the provided definitions.



It should output a new CSV file with two key modifications:

A new column named is\_pii with a True or False value, representing your detection.

All identified PII data points must be redacted or masked (e.g., \[REDACTED\_PII] or a masked version like 98XXXXX4321).

Your solution will be judged on its accuracy, efficiency, and how well it handles false positives.



**Hint:** Consider using techniques like regular expressions for well-structured data, or more advanced methods like Named Entity Recognition (NER) and other machine learning approaches for unstructured data. A hybrid approach that combines these methods is often a robust solution.



###### **2. Propose a Deployment Strategy**

Based on the conceptual architecture, propose a detailed deployment strategy for your PII solution.

The proposed solution can be at any layer (e.g., a DaemonSet, a Sidecar container, an API Gateway plugin, a Browser extension, a BotManager plugin, etc.).

Think critically about where your solution would be most effective. Should it live at the network level, a specific application layer, or even within an internal tool? Explain where your code would live and justify your choices in terms of scalability, latency, cost-effectiveness, and ease of integration.

Your proposal must be a brief text document (e.g., in Markdown).

Definition of PII \& Non-PII

Your solution must adhere strictly to these definitions to achieve a high score.



**A. PII (Standalone)**

These data points are PII on their own and can be used to uniquely identify an individual.

* Phone Number: Any 10-digit number.
* Aadhar Card Number: A 12-digit number (e.g., 1234 5678 9012).
* Passport Number: A common alphanumeric format (e.g., P1234567).
* UPI ID: A username-based or number-based ID (e.g., user@upi, 9876543210@ybl).





**B. PII (Combinatorial)**

These data points become PII only when two or more of them appear in the same record.

* Name: Full names with both first and last names.
* Email Address: Any valid email format.
* Physical Address: An address with street, city, and pin code.
* Device ID / IP Address: Only when tied to a specific user context.





**C. Non-PII (False Positives to Avoid)**

These are examples of data that should NOT be classified as PII, even if they might look like it. Correctly classifying these as non-PII is crucial for your score.

* A first name or a last name alone (e.g., "John," "Smith").
* An email address appearing without any other combinatorial PII in the same record.
* A standalone city, state, or pin code.
* A transaction ID, order ID, or product description.
* Any single attribute from list B not combined with another from list B.

###### 

###### **Scoring System**

Your code will be run against a hidden test dataset. The final score is based on the following:



Detection Accuracy (70%)

F1-score on True/False labels

+1 point: Correct PII identification

-0.5 points: False positive

-1 point: Missed PII



Redaction Quality (20%)

Proper masking of identified PII



Code Quality (10%)

Clean, efficient implementation



**Target: F1-Score ≥ 0.85 for passing, ≥ 0.95 for excellence**



Deployment Feasibility (30%)

The quality and practicality of your architectural proposal.

How well it addresses the constraints of latency, cost, and scale.

Creativity and novelty of the solution.



##### **Rules of Engagement**

To ensure a fair and objective assessment, the following rules apply:

* The challenge is designed to be completed in 2 hours.
* Your solution must be your own work. The use of general-purpose large language models or AI tools (e.g., ChatGPT, Gemini, etc.) to generate code or a deployment proposal is strictly prohibited and will lead to immediate disqualification.
* You may use standard libraries and open-source frameworks for your chosen programming language. (Python preferred)
* Your solution must be self-contained and runnable from a single script.



###### **Deliverables**

* Python File: detector\_full\_candidate\_name.py
* Generated Output: redacted\_output\_candidate\_full\_name.csv
* Execution Command: python3 detector\_full\_candidate\_name.py iscp\_pii\_dataset.csv
* Github Url With all the files: upload all the files and share the github url in flag input



###### **Input Format**

**CSV file with columns:** record\_id, Data\_json

**All JSON Keys in the Dataset:**

customer\_id, phone, order\_value, name, email, city, first\_name, product, category, aadhar, transaction\_type, product\_id, address, ip\_address, pin\_code, product\_category, upi\_id, amount, last\_name, order\_id, passport, booking\_reference, device\_id, app\_version, transaction\_id, status, order\_date, state, product\_name, age, verification\_status, query\_type, merchant, product\_description, price, sms\_consent, username, last\_login, kyc\_status, region, warehouse\_code, contact, carrier, subscription\_type, renewal\_date, brand, model, size, currency, exchange\_rate, notification\_preference, product\_rating, review\_count, family\_size, delivery\_zone, app\_name, version, issue\_date, profession, address\_proof, ticket\_id, search\_query, filters, auto\_debit, state\_code, gst\_number, feature\_flag, enabled, discount\_code, validity, nationality, wishlist\_count, biometric\_status, payment\_gateway, transaction\_fee, travel\_insurance, coverage, military\_service, ncc\_certificate, conference\_call, participants\_limit, jewelry\_insurance, premium, diplomatic\_immunity, official\_travel, property\_registration, stamp\_duty, music\_streaming, offline\_downloads, concert\_tickets, artist\_alerts, artist\_visa, multi\_entry, performance\_permit, comedy\_club, performance\_rights

###### 

###### **Expected Output Format**

CSV file with columns: record\_id, redacted\_data\_json, is\_pii

Example Output:

record\_id,redacted\_data\_json,is\_pii

1,"{""phone"": ""98XXXXXX10"", ""order\_value"": 1299}",True

2,"{""name"": ""JXXX SXXXX"", ""email"": ""joXXX@gmail.com""}",True

