# ☕ AI Customer Support Email Automation | n8n + OpenAI

An end-to-end AI-powered customer support automation workflow built with **n8n**, **OpenAI**, and **Gmail** for a fictional coffee brand, **AwesomeCoffee**.

## 📌 Problem Statement

AwesomeCoffee receives approximately **10,000 customer support emails per week**, making it difficult for the support team to manually review, categorize, and respond to every inquiry in a timely manner.

This workflow automates the first level of customer support by intelligently classifying emails, understanding customer intent, generating professional responses, and escalating complex cases when required.

---

## 🚀 Workflow

1. **Gmail Trigger**

   * Polls the inbox every minute for new customer emails.

2. **Email Classification**

   * Determines whether an email is a genuine customer support request or spam/irrelevant.

3. **AI Support Agent**

   * Identifies the customer's issue category.
   * Extracts relevant information from the email.
   * Checks whether sufficient information is available to resolve the issue.
   * Requests only the missing information when necessary.
   * Generates a professional, empathetic, customer-ready email.
   * Uses company policies and communication guidelines to ensure consistent responses.

4. **Automatic Email Response**

   * Sends the AI-generated response back to the customer using Gmail.

5. **Human Escalation**

   * Escalates sensitive or high-risk cases such as legal complaints, fraud, chargebacks, privacy concerns, or media inquiries for manual review.

---

## 📂 Supported Issue Categories

* Refund Requests
* Return Requests
* Damaged Products
* Wrong Item Received
* Missing Items
* Shipping Delays
* Order Tracking
* Subscription Cancellation
* Subscription Modification
* Product Quality Complaints
* Billing Issues
* Account Access Issues
* Wholesale Inquiries
* Partnership Requests
* General Feedback
* Other

---

## ✨ Key Features

* AI-powered email understanding
* Automatic spam/genuine email classification
* Intelligent issue categorization
* Context-aware response generation
* Professional customer communication
* Gmail integration
* Human escalation for sensitive cases
* Modular n8n workflow for easy customization

---

## 🛠 Tech Stack

* n8n
* OpenAI
* Gmail API
* AI Agents
* Prompt Engineering

---

## 📈 Future Improvements

* Retrieval-Augmented Generation (RAG) using a company knowledge base
* CRM integration (HubSpot/Zoho/Salesforce)
* Ticket creation (Jira/Zendesk/Freshdesk)
* Sentiment analysis
* Customer priority scoring
* Slack or Microsoft Teams notifications
* Analytics dashboard for support metrics
* Vector database integration for policy retrieval

---

## 🎯 Learning Outcomes

This project demonstrates practical experience with:

* AI workflow automation
* LLM prompt engineering
* Customer support automation
* Email workflow orchestration
* Business process automation using n8n
* AI agent design
* Human-in-the-loop escalation strategies

---

> This project was built as a portfolio project to showcase how AI and workflow automation can streamline customer support operations while maintaining a professional customer experience.
