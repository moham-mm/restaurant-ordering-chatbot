# Restaurant Ordering Chatbot

An n8n chat agent that takes a food order in conversation, checks the menu and the prices, confirms the total with the customer, and writes the order where the kitchen can see it. The same sheet gives the owner a running view of the day.

Demo video (25 seconds): [restaurant-order-bot-demo.mp4](restaurant-order-bot-demo.mp4)

## The problem

Small restaurants take orders in chat or on the phone, and then someone retypes each one into a spreadsheet. Orders get lost, prices get typed wrong, and the kitchen finds out late.

## How it works

- **Chat Trigger** opens a conversation with the customer.
- **AI Agent** with memory holds the order across turns, so the customer can add, change or remove items.
- **Tool: get menu rows** reads the menu tab (Item, Size, Price) so prices come from the sheet, not from the model.
- **Tool: append order** writes the confirmed order as one row: order time, customer, items, total, status `New`. It is called only after the customer confirms.
- **Kitchen and owner views** read the same orders sheet: the kitchen works down the queue of `New` orders, the owner sees what the day has taken.
- The agent replies in the customer's language, Egyptian Arabic when the customer writes Arabic.
- Order time is set by the workflow (`$now`), not by the model, after an early version invented dates.

## How to run it

1. A Google Sheet with two tabs. `menu`: Item | Size | Price. `orders`: OrderTime | Customer | OrderItems | Total | Status.
2. n8n with a Google Sheets credential and an OpenRouter credential.
3. Import the workflow JSON, point the two Google Sheets nodes at the sheet, activate, open the chat.

## What is still missing

- The menu rows are sample data, not a real restaurant's prices.
- It runs locally only, so there is no hosted chat URL to try.
- No payment step: the order is confirmed and handed to the kitchen, payment stays offline.
- The kitchen screen and the owner profit view are a separate web app built on the same orders sheet. It has no public URL yet, so there is nothing to click.
- **Included:** `workflows/restaurant-ordering-chatbot.json`, an n8n export you import into your own n8n. It is not a runnable app: the credentials were removed before publishing, so you attach your own Google Sheets and OpenRouter credentials after importing.
- **To add:** a screenshot of the kitchen screen and one of the owner profit view.
