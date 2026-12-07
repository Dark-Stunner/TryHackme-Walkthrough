# 💻 TryHackMe Walkthrough: Computer Types

![TryHackMe Room Banner](images/01-room-banner.png)

| | |
|---|---|
| **Room** | Computer Types |
| **Module** | Computer Fundamentals (Pre Security) |
| **Room URL** | [https://tryhackme.com/room/computertypes](https://tryhackme.com/room/computertypes) |
| **Difficulty** | Beginner |
| **Topic** | Different types of computers, from laptops to the tiny chips inside your coffee machine |

> 📌 Explore the different types of computers, from laptops to the tiny chips inside your coffee machine.

> ⚠️ **Spoiler warning:** This write-up includes the room's answers and flag. Try the room yourself first.

---

## 📑 Table of Contents

- [Task 1: Introduction](#task-1--introduction)
- [Task 2: Sophia's Summer of Hidden Computers – Month 1](#task-2--sophias-summer-of-hidden-computers--month-1)
- [Task 3: Sophia's Summer of Hidden Computers – Month 2](#task-3--sophias-summer-of-hidden-computers--month-2)
- [Task 4: Why Computers Come in Different Flavours](#task-4--why-computers-come-in-different-flavours)
- [Task 5: Summary](#task-5--summary)
- [Key Takeaways](#-key-takeaways)

---

## Task 1 – Introduction

The room tells a story about **Sophia**, who is trying to connect a new device to her home WiFi when she notices a network called "NexusCool Fridge X17." Her neighbour has bought a **smart refrigerator**: a fridge with a built-in computer that can connect to the internet.

It makes her realize that computers are no longer just laptops and phones. They are quietly built into everyday objects, from kitchen appliances to doorbells. She looks forward to learning more during her upcoming summer internship.

### 🎯 Learning Objectives

After completing this room, you will be able to:

- **Identify and distinguish** between different types of computers
- Recognize computers you use **directly** (laptops, smartphones) and **indirectly** (servers, IoT devices, embedded systems)
- Understand **what makes each type suited to its purpose**

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | Ready to find the hidden computers? | No answer needed |

![Task 1 answer box](images/02-task1-answer-box.png)

---

## Task 2 – Sophia's Summer of Hidden Computers – Month 1

During her first month at **Nova Labs**, Sophia learns that four types of computers often look similar but serve very different purposes.

### 📊 The First Four Computer Types

![Laptop, Desktop, Workstation, and Server comparison table](images/03-laptop-desktop-workstation-server-table.png)

| Computer Type | Screen and Keyboard | Main Purpose |
|---------------|---------------------|--------------|
| **Laptop** | Yes | Portable everyday computing |
| **Desktop** | Yes | Sustained performance at a fixed location |
| **Workstation** | Yes | Precision and reliability for professional tasks |
| **Server** | No | Providing services to many users over a network |

### 🧑‍🏫 How Sophia Learned the Difference

#### 💻 Laptop
Sophia began with the computer she already knew best. It was perfect for emails and documents, but when she pushed it with long tasks, it **slowed down**. Her mentor Gabriel explained that laptops are built to be portable, and **staying cool in a small, battery-powered device is difficult**.

![Laptop cooling demo: tiny fan, heat pipes, and heat sink lead to throttling under load](images/04-laptop-cooling-demo.png)

#### 🖥️ Desktop
Next, she tried a desktop. It stayed in one place, used wall power, and had **better cooling**. The same task ran smoothly for much longer. Desktops are designed for **consistency rather than mobility**.

![Desktop cooling demo: large fans, airflow space, and tower cooler give sustained performance](images/05-desktop-cooling-demo.png)

#### 🧪 Workstation
For professional work such as **simulations and 3D models**, Gabriel showed her a workstation. It looked like a desktop but was built differently. Workstations prioritize **accuracy and reliability**, using specialized components to reduce errors during long or complex computations.

#### 🗄️ Server
Finally, Gabriel took her to a room full of machines with **no screens at all**. These were servers. They run continuously, answering requests from **multiple users simultaneously**. Sophia never touched them directly, but they powered the tools she used every day.

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | Which computer type usually runs without a dedicated screen and keyboard? | `Server` |
| Q2 | What kind of computer with specialized components would one buy to carry out precision work? | `Workstation` |

![Task 2 answers submitted](images/06-task2-answers.png)

---

## Task 3 – Sophia's Summer of Hidden Computers – Month 2

By her second month, Sophia started noticing computers she had never interacted with directly. The most powerful computer most people own **fits in their pocket**, but millions more hide inside everyday objects such as doors, lamps, and coffee machines.

### 📊 More Computer Types

![Smartphone, Tablet, IoT device, and Embedded computer table](images/07-smartphone-tablet-iot-embedded-table.png)

| Type | What It Is | Examples |
|------|-----------|----------|
| **Smartphone** | Pocket-sized computer optimized for battery life and connectivity | iPhone, Android phone |
| **Tablet** | Touch-first computer with a larger screen | iPad, drawing tablet |
| **IoT device** | Network-connected device with a single purpose | Thermostat, smart doorbell, fitness tracker |
| **Embedded computer** | Computer built into another device | Coffee maker controller, automatic door sensor, lamp dimmer chip |

### 🔍 IoT vs. Embedded

Both can be **small and single-purpose**. The difference is **connectivity**:

| | IoT Device | Embedded Computer |
|---|-----------|-------------------|
| **Network connection** | Connects to a network to report data or receive commands | Might not connect to anything |
| **Where it works** | Often a standalone smart device | Inside another machine, often for years without anyone knowing it exists |

> 🚪 **Example:** Sophia walked through automatic doors every day at Nova Labs. A tiny computer inside the door frame was detecting her movement and signalling the motor to open. That is **embedded computing**: invisible, reliable, and everywhere.

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | What is the currently most popular pocket-sized computer? | `Smartphone` |
| Q2 | What kind of computer would you expect to find in a coffee machine? | `Embedded Computer` |

![Task 3 answers submitted](images/08-task3-answers.png)

---

## Task 4 – Why Computers Come in Different Flavours

Sophia asked the question that had been bothering her all summer: why do computers come in so many different forms? Gabriel's reply: **"Because every design is a trade-off."**

### ⚖️ The Trade-Offs

| Trade-Off | Explanation |
|-----------|-------------|
| **Mobility costs power** | Smaller, portable computers must sacrifice sustained performance |
| **Reliability costs money** | Servers and critical systems use redundancy (extra power supplies and disks) to avoid failure |

### 🧱 Building Blocks to Know

| Term | Meaning |
|------|---------|
| **ECC memory** | RAM that can detect and correct a single flipped bit. Servers and workstations use it, most laptops do not |
| **Redundancy** | Keeping a spare. A server with two power supplies keeps running if one fails, and two mirrored disks keep your data if one dies |
| **HDD** | Hard disk drive: cheap, spinning, slower |
| **SSD** | Solid-state drive: faster, no moving parts |

> 💡 Portable devices trade **sustained speed** for **battery life and low heat**, while servers trade **cost** for **reliability**.

**Purpose shapes everything:** You *touch* a phone. You *ask* a server for information. An IoT device works quietly without demanding attention.

> ✅ **There is no best computer. There is only the right tool for the job!**

### 🧪 Interactive Challenge

Go through the attached static site and pick the right parts for each computer to get the flag.

![Task 4 result screen with flag and Nova Labs certificate](images/09-task4-flag-certificate.png)

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | Go through the attached static site and get the flag | `THM{8_computer_types}` |

![Task 4 answer submitted](images/10-task4-answer-submitted.png)

---

## Task 5 – Summary

Sophia's final report began: *"I arrived thinking computers had screens and keyboards. I leave knowing they are everywhere, especially where I do not see them."*

This room covered **eight types of computers** and how decisions are made when choosing one over another. The most critical computers are not always the fastest or flashiest. Sometimes they are the silent chips that keep doors opening, planes flying, and coffee machines brewing.

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | Room Complete | No answer needed |

![Task 5 room complete](images/11-task5-room-complete.png)

---

## 💡 Key Takeaways

- There are **eight types of computers** in this room: laptop, desktop, workstation, server, smartphone, tablet, IoT device, and embedded computer.
- **Laptops** are portable but struggle with sustained heat, **desktops** offer consistent performance, **workstations** prioritize accuracy and reliability, and **servers** serve many users over a network.
- **IoT devices** connect to a network. **Embedded computers** may not connect to anything at all.
- Every design is a **trade-off**: mobility costs power, and reliability costs money.
- **ECC memory** and **redundancy** are why servers and workstations are more reliable.
- There is **no best computer, only the right tool for the job**.
- 🔐 **Security link:** Every connected device is a potential entry point, including smart fridges and doorbells. Knowing what kinds of computers exist is the first step to securing them.

---

## 🔗 Related Links

- 🎓 [TryHackMe: Computer Types](https://tryhackme.com/room/computertypes)
- 📘 Previous room: [Inside a Computer System](https://github.com/Dark-Stunner/TryHackme-Walkthrough/tree/main/Inside%20a%20Computer%20System)
- 🗺️ Part of my [Cybersecurity Roadmap](https://github.com/Dark-Stunner/Complete-Cybersecurity-Roadmap) (Phase 1: IT Foundations)

---

*📝 Written as part of my cybersecurity learning journey. Answers and flags are included for reference.*
