# 🌐 TryHackMe Walkthrough: Client-Server Basics

![TryHackMe Room Banner](images/01-room-banner.png)

| | |
|---|---|
| **Room** | Client-Server Basics |
| **Module** | Computer Fundamentals (Pre Security) |
| **Room URL** | [https://tryhackme.com/room/clientserverbasics](https://tryhackme.com/room/clientserverbasics) |
| **Difficulty** | Beginner |
| **Topic** | The basics of the Client-Server model |

> 📌 This room teaches the basics of the Client-Server model.

> ⚠️ **Spoiler warning:** This write-up includes the room's answers. Try the room yourself first.

---

## 📑 Table of Contents

- [Task 1: Introduction](#task-1--introduction)
- [Task 2: Pizza Delivery](#task-2--pizza-delivery)
- [Task 3: Web Communication in Practice](#task-3--web-communication-in-practice)
- [Task 4: Conclusion](#task-4--conclusion)
- [Key Takeaways](#-key-takeaways)

---

## Task 1 – Introduction

Initially, most computers worked **alone**: they stored their own files, ran their own programs, and did not communicate with other computers.

Then organizations around the world started **interconnecting systems** to exchange information and share resources regardless of distance. Networks such as **ARPANET, CYCLADES, NPL, and NSFNET** paved the way for the modern internet.

Just like people in society specialize in particular skills and offer them as a service, interconnected systems started to **specialize** too. So how can one computer system use a service on another? That is what this room answers.

### 🎯 Learning Objectives

- Understand the **Client-Server model**
- Understand the following concepts on a surface level: **DNS, Client, Server, Port, Protocol, Network**

### ✅ Prerequisites

- [Inside a Computer System](https://github.com/Dark-Stunner/TryHackme-Walkthrough/tree/main/Inside%20a%20Computer%20System)
- [Computer Types](https://github.com/Dark-Stunner/TryHackme-Walkthrough/tree/main/Computer%20Types)

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | Let's go! | No answer needed |

![Task 1 answer box](images/02-task1-answer-box.png)

---

## Task 2 – Pizza Delivery

One of the easiest ways to explain how computers provide services to other computers is an **analogy**: a shop offering services to its customers.

> 🍕 **The story:** It's Friday night, and Alice and Bob feel like having pizza. Alice looks at Luigi's Pizza's menu and tells Bob which pizza she wants. Bob drives to Luigi's, using his GPS to find the address, and orders: *"Get me a large pepperoni pizza and a coke."* The employee acknowledges the order and makes the pizza. Bob brings it home and they enjoy pizza night.

It seems simple, but each step maps to how computer systems interact.

![Pizza analogy: Client & Server, Request & Response, Protocol, Port, and DNS](images/03-pizza-analogy-overview.png)

### 🗺️ Analogy Quick Reference

| Pizza Analogy | Computer Concept |
|---------------|------------------|
| Alice (and Bob) ordering | **Client** (e.g., a web browser) |
| Luigi's Pizza | **Server** (the system that serves the resource) |
| The order and the pizza handed back | **Request** and **Response** |
| Bob, the language, and the menu | **Protocol** (the rules of communication) |
| The specific door for each service | **Port** |
| The GPS turning a name into coordinates | **DNS** (name → IP address) |

---

### 👥 Service, Client, Server

Alice and Bob choose to use the pizza takeaway **service**. Alice is the **client** who passes her order along to the **server** at Luigi's.

In computer terms, Alice uses a **browser** to navigate to a website. The browser is the **client** that requests the webpage, and the **server** is the system that serves it.

> 💡 **The client is always the one that initiates the request.**

---

### 🔁 Request and Response

Alice requested a large pepperoni pizza **from Luigi's**, not from Bob. Bob only carried the request.

If the request is **not formatted correctly** or the requested resource is **unavailable**, we get an **error response**. For example, Bob returns with the message that there were no pepperoni pizzas, or that the server did not understand the order.

In computer terms, the browser (client) requests a webpage from a server, which then sends the webpage back to the client.

---

### 📜 Protocol

We rarely think about language until we travel abroad. Alice phrases her request in a language Luigi's understands and uses the menu to know what she can order. Bob understood both the request and the response, and carried them back and forth.

We can compare Bob to a **protocol**. A protocol defines **how a client can communicate with a server**, including:

| What a Protocol Defines | Pizza Example |
|-------------------------|---------------|
| Which commands the client and server understand | The `get` command |
| How a request is structured | First the command, then the order |
| What syntax is used | Alice uses English |
| What response goes with which request | A request for pizza returns the available pizza |
| What response to give to faulty requests | "No pepperoni pizza available" |

---

### 🚪 Port

A **port** identifies a **specific service** running on a system. To use a service, a client must connect using the **correct port**.

- Imagine Luigi's takeaway requires everyone to enter through **one specific door**. A service on a server listens on a specific port in the same way.
- If Luigi's offers several services, each uses a different door: **door A** for takeaway, **door B** for the restaurant, **door C** for delivery.
- Similarly, a **single server can run multiple services** at the same time, each identified by a **different port**.

---

### 🧭 DNS

When Alice sent Bob her request, only the **name** of the pizza place was known, which isn't enough to reach it. So Bob typed "Luigi's Pizza" into his GPS, which returned the coordinates.

**DNS (Domain Name Service)** works the same way: when you enter a website name, DNS **resolves it to the server's location**. These coordinates are called an **Internet Protocol (IP) address**. Think of an IP address as the home address (street, number, postal code, city, country) of a computer system.

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | What do we use to identify a specific service on a server? | `Port` |
| Q2 | What do we call the address of a server? | `Internet protocol address` |

![Task 2 answers submitted](images/04-task2-answers.png)

---

## Task 3 – Web Communication in Practice

**HTTP(S)** (Hypertext Transfer Protocol, Secure) is a **stateless** client-server protocol used for the World Wide Web. Each request is processed **independently**, and the server does not retain information about previous requests.

Modern websites add **statefulness at the application level**. For example, when you log in, the server creates a **session identifier** (often stored in a **cookie or token**) that is sent with every later request. Without it, you would need to log in again on every request, because the server would have no memory of your previous login.

### 📨 HTTP Methods

In the HTTP specifications (RFC documents) there are **9 core commands**, called **methods**:

| Method | Short Description |
|--------|-------------------|
| **GET** | Retrieve a resource |
| **POST** | Send data to the server |
| **PUT** | Replace or create a resource |
| **DELETE** | Remove a resource |
| **PATCH** | Partially modify a resource |
| **HEAD** | Like GET, but returns headers only |
| **OPTIONS** | Ask which methods the server supports |
| **CONNECT** | Establish a tunnel to the server |
| **TRACE** | Echo back the request, for diagnostics |

This room focuses on one of the two most common methods: **GET**.

### 📥 GET

The GET method **retrieves a resource from a web server**, for example `GET https://tryhackme.com/index.php`, which retrieves the homepage.

You don't type this request yourself. When you enter `https://tryhackme.com` in a browser (the **client**), it builds the message behind the scenes. The web server then sends a response that includes a **status code** and the requested information.

![HTTP communication: the client sends GET /index.html and the server answers 200 OK](images/05-http-communication-flow.png)

---

### 🧪 Hands-On: Inspect a GET Request

1. Click **Start Lab Machine**. A split-screen opens. If it doesn't, click **Start Split-screen** at the top of the room.
2. On the lab machine's Desktop, open **Firefox**. The page `http://httpdemo.local:8080` should load.
3. Press **F12** (or right-click → **Inspect**) to open the **Firefox Developer Tools**.
4. Click the **Network** tab.
5. **Reload the page** and watch the GET requests appear.

![Firefox Developer Tools Network tab showing GET requests](images/06-devtools-network-tab.png)

Click the **first entry** to see more details. The right-hand panel shows information about the request:

![GET request details panel](images/07-get-request-details-panel.png)

| Field | What It Tells Us |
|-------|------------------|
| **Scheme** | Which protocol was used: HTTP or HTTPS |
| **Host** | The name of the host we request resources from |
| **Filename** | Which file we requested. Here it is `/`, which translates to `index.html` |
| **Address** | The IP address where the site is hosted. Here it is `127.0.0.1`, because the site runs on the same device |
| **Status** | Whether the request was successful. Here we got `200 OK` |

### 📦 Request and Response Structure

A server response has **two parts**:

| Part | Contents |
|------|----------|
| **Response header** | Metadata about the response |
| **Response body** | The requested content |

Click the **Response** tab to see the body. In this example it is the index page of the site in HTML:

![Response tab showing the page's HTML](images/08-response-tab-html.png)

---

### ❓ Questions

**Q1: What would be the host in the following URL? `https://www.iamlearning.thm/contact`**

![Developer tools showing the request to the contact URL](images/09-task3-q1-devtools-contact-url.png)

**Q2: What would be the scheme in the following URL? `https://www.iamlearning.thm/contact`**

![GET request details showing scheme, host, and filename](images/10-task3-q2-get-scheme-host-filename.png)

| # | Question | Answer |
|---|----------|--------|
| Q1 | What would be the host in the following URL? `https://www.iamlearning.thm/contact` | `www.iamlearning.thm` |
| Q2 | What would be the scheme in the following URL? `https://www.iamlearning.thm/contact` | `https` |

> 🔎 **How to read a URL:** `https://www.iamlearning.thm/contact` → **scheme** = `https`, **host** = `www.iamlearning.thm`, **filename/path** = `/contact`

![Task 3 answers submitted](images/11-task3-answers.png)

---

## Task 4 – Conclusion

In this room we explored how devices on the internet offer services to each other. The **client initiates** the communication and the **server replies**, just like ordering a pizza.

We then looked at **HTTP**, the protocol used for websites, and saw what a real client request and server response look like behind the scenes.

Next, we look at the infrastructure that supports these services. The next room covers the basics of [virtualization](https://tryhackme.com/room/virtualisationbasics).

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | On to the next room! | No answer needed |

![Task 4 answer box](images/12-task4-answer-box.png)

---

## 💡 Key Takeaways

- The **client always initiates** the request, and the **server** responds.
- A **protocol** defines the commands, structure, syntax, and error handling for communication.
- A **port** identifies a specific service on a server. One server can run many services on different ports.
- **DNS** resolves a name (like a website) into an **IP address**.
- **HTTP(S)** is **stateless**. Sessions, cookies, and tokens add state at the application level.
- HTTP has **9 core methods**. **GET** retrieves a resource.
- In a URL like `https://www.iamlearning.thm/contact`: **scheme** = `https`, **host** = `www.iamlearning.thm`, **filename** = `/contact`.
- A status of **`200 OK`** means the request was successful.
- The browser **Developer Tools → Network tab** lets you inspect real requests and responses.
- 🔐 **Security link:** Almost every web attack involves manipulating requests sent to servers. Understanding requests, responses, methods, and ports is the foundation for web security.

---

## 🔗 Related Links

- 🎓 [TryHackMe: Client-Server Basics](https://tryhackme.com/room/clientserverbasics)
- 📘 Previous rooms: [Inside a Computer System](https://github.com/Dark-Stunner/TryHackme-Walkthrough/tree/main/Inside%20a%20Computer%20System) · [Computer Types](https://github.com/Dark-Stunner/TryHackme-Walkthrough/tree/main/Computer%20Types)
- 🗺️ Part of my [Cybersecurity Roadmap](https://github.com/Dark-Stunner/Complete-Cybersecurity-Roadmap) (Phase 1: IT Foundations)

---

*📝 Written as part of my cybersecurity learning journey. Answers are included for reference.*
