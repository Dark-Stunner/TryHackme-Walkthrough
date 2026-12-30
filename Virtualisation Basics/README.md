# 🧊 TryHackMe Walkthrough: Virtualisation Basics

![TryHackMe Room Banner](images/01-room-banner.png)

| | |
|---|---|
| **Room** | Virtualisation Basics |
| **Module** | Computer Fundamentals (Pre Security) |
| **Room URL** | [https://tryhackme.com/room/virtualisationbasics](https://tryhackme.com/room/virtualisationbasics) |
| **Difficulty** | Beginner |
| **Topic** | Why virtualisation powers modern IT, improving efficiency and safely isolating environments |

> 📌 Learn why virtualisation powers modern IT, improving efficiency and safely isolating environments.

> ⚠️ **Spoiler warning:** This write-up includes the room's answers. Try the room yourself first.

---

## 📑 Table of Contents

- [Task 1: Introduction](#task-1--introduction)
- [Task 2: Virtualization Overview](#task-2--virtualization-overview)
- [Task 3: Virtualization Components](#task-3--virtualization-components)
- [Task 4: Managing Virtual Machines](#task-4--managing-virtual-machines)
- [Task 5: Conclusion](#task-5--conclusion)
- [Key Takeaways](#-key-takeaways)

---

## Task 1 – Introduction

In previous rooms, you learned the components of a computer and how they communicate. In this room, you learn how companies **optimize those components** to reduce costs and build flexible, scalable systems that power the modern internet. The concept is called **virtualization**.

![Virtualization illustration: one physical server serving many devices](images/02-intro-illustration.png)

Have you ever considered how expensive and inefficient it would be if **every piece of software or every website required its own physical server**? Virtualization was created to solve exactly this problem.

> 🧑‍💼 **The scenario:** Your manager asked for help improving the hardware utilization of a computer that hosts a website. Let's explore virtualization and help!

### 🎯 Learning Objectives

- Understand why managing applications on **individual physical servers is inefficient**
- Learn how virtualization addresses **hardware utilization and scalability** challenges
- Understand the **components of a lab machine**
- Learn how **containers** have further optimized hardware utilization for applications

### ✅ Prerequisites

- [Inside a Computer System](https://github.com/Dark-Stunner/TryHackme-Walkthrough/tree/main/Inside%20a%20Computer%20System)
- [Computer Types](https://github.com/Dark-Stunner/TryHackme-Walkthrough/tree/main/Computer%20Types)
- [Client-Server Basics](https://github.com/Dark-Stunner/TryHackme-Walkthrough/tree/main/Client%20-%20Server%20Basics)

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | Let's go! | No answer needed |

![Task 1 answer box](images/03-task1-answer-box.png)

---

## Task 2 – Virtualization Overview

Before virtualization, the rule of thumb in IT was:

> **"One server = one application."**

In the early days, each physical machine had a single clear purpose, such as hosting a website or storing data. As businesses added services, they simply added more physical servers. This "one job per box" approach became the standard for building reliable systems.

A company that wanted a website, a database, an email service, and an internal app needed **separate physical servers for each one**.

![One server per application: web server, database server, and marketing site, with money being wasted](images/04-one-server-one-application.png)

### ⚠️ The Problems

| Problem | Explanation |
|---------|-------------|
| **High cost** | Multiple servers are expensive: hardware, electricity, cooling, maintenance, and data center space |
| **Low utilization** | Most applications don't use a server's full capacity. Many servers stayed at **5–20% usage**, wasting CPU, memory, and storage |
| **Slow deployment** | Setting up new physical servers could take **days or weeks** |
| **Hard to scale** | If an application suddenly needed more resources, you often had to buy **yet another server** |

In short, companies were paying a lot for hardware that wasn't being fully used.

### 🤝 The Need for Sharing Hardware Safely and Efficiently

Virtualization introduced a new idea: **"What if multiple applications could share the same physical server safely?"**

A virtualization layer called a **hypervisor** was introduced. It acts as a **referee** between lab machines and lets each virtual computer behave independently, like a physical computer.

### 🏢 The Building Analogy

**Without virtualization:** One person lives alone in a 10-floor building.
- They use only one floor but must maintain the entire building: electricity, cleaning, water, and security.
- Most of the building stays empty and wasted.
- It's expensive, inefficient, and unnecessary for their needs.

**With virtualization:** The building is divided into separate apartments.
- Each apartment has its own door, walls, kitchen, and privacy.
- Different people live independently without bothering each other.
- They all share the building's main structure (electricity, water, elevators), which makes it cheaper and more efficient.

![Building analogy: wasted resources on a physical server vs. virtual machines managed by a hypervisor](images/05-building-analogy.png)

| Building Analogy | Virtualization Concept |
|------------------|------------------------|
| The building | The **physical server** |
| The apartments | **Lab machines (VMs)** |
| The tenants | **Applications or operating systems** |
| The building manager | The **hypervisor** (software that divides the building safely) |

Each virtual computer, known as a **Lab Machine (VM)**, acts as an independent system with its **own operating system, apps, and settings**, even though they all share the same physical hardware underneath.

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | What does virtualization enable multiple applications to share? | `Physical server` |
| Q2 | What is the name of the software that manages the resources for each lab machine? | `Hypervisor` |

![Task 2 answers submitted](images/06-task2-answers.png)

---

## Task 3 – Virtualization Components

### 🧑‍💼 Hypervisor (The Building Manager)

A **hypervisor** is the core technology behind virtualization. It is the software that **creates and manages lab machines**. It:

- Divides a physical computer into **multiple virtual ones**
- Gives each lab machine its **own share of CPU, memory, and storage**
- Keeps everything **isolated and safe**
- Manages the **life cycle** of lab machines (start, stop, pause, clone, delete)

#### Two Types of Hypervisors

| Type | How It Runs | Best For |
|------|-------------|----------|
| **Type 1** | Runs **directly on the physical hardware** | Fast and efficient, ideal for **servers and professional environments** |
| **Type 2** | Runs **within an existing operating system** | Easy to install, ideal for **learning, testing, or small setups** |

The table below shows which use case suits each type. All use cases can run on both, but this is not the best approach given each type's main objectives.

![Use case table: which hypervisor type fits which use case](images/07-hypervisor-use-case-table.png)

| Use Case | Type 1 | Type 2 |
|----------|:------:|:------:|
| Test malicious files | | ✅ |
| Production server | ✅ | |
| Database server | ✅ | |
| Software testing | | ✅ |
| Kali Linux | | ✅ |
| Data center | ✅ | |

> 🛡️ **Safety note:** When using virtualization to test malicious files, make sure the **host machine does not become infected** by the malware in the guest machine. One approach is to use **different operating systems** for guest and host. Another is to **isolate the guest machine** so it does not communicate with the host.

---

### 🏠 Lab Machines (The Apartments)

A **Lab Machine (VM)** is a virtual computer created by the hypervisor. Even though it is virtual, it behaves like a real machine:

- It has its own **virtual CPU, RAM, storage, and network**
- It can run **any operating system** (Windows, Linux, etc.)
- It is **completely isolated** from other VMs. If one VM breaks, the others keep working

You can deploy VMs on your own computer with tools such as **Oracle VirtualBox** and **VMware Workstation**. These act as **Type 2 hypervisors** and let you run multiple operating systems such as Windows, Linux, and macOS.

**When you might need one:**
- You need to work on a different OS like **Kali Linux**, but can't buy another whole system. Install a hypervisor and run a Kali VM on it.
- You want to **test whether a file is malicious**, so you set up an isolated lab machine to protect your main computer.

---

### 📦 Containers (The Rooms Inside the Apartment)

A **container** is a lightweight, isolated environment that runs a **single application** and everything needed to support it. Instead of bringing a whole separate operating system, a container **borrows the core of the existing system** by running on the **kernel**, the part of an operating system that communicates with the hardware and manages resources such as memory and running programs.

Because containers share this kernel, they **start quickly and use fewer resources** than full lab machines. But they must **match the host system's type**. For example, you can't run a Windows container on a Linux machine.

Containers behave like small, self-contained spaces because:

- They **package the application and its dependencies** (libraries, tools, versions)
- They **share the host's operating system**, so they start almost instantly
- They remain **isolated from each other**, so a misbehaving container doesn't affect the others
- They **run consistently on any machine**, which makes them perfect for development, testing, and scalable deployments

The easiest way to deploy containers in a VM is **Docker**, an open-source platform that simplifies building, deploying, and running applications using containerization.

### 🔍 VM vs. Container

| | Lab Machine (VM) | Container |
|---|------------------|-----------|
| **Includes** | A full separate operating system | The app and its dependencies only |
| **Shares** | Physical hardware (through the hypervisor) | The host's kernel |
| **Startup** | Slower | Almost instant |
| **Resource use** | Heavier | Lighter |
| **Limitation** | Can run any OS | Must match the host system's type |

The image below shows the relationship between hypervisors, VMs, and containers:

![Physical server, Hypervisor, Virtual Machines A and B, and Containers A and B](images/08-hypervisor-vm-container-diagram.png)

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | Suppose a user wants to deploy a study lab on their machine to practice exercises for a cyber security certification. Which type of hypervisor will they use? | `type 2` |
| Q2 | Suppose a company wants to host multiple small applications in the same lab machine. What should they use? | `containers` |

![Task 3 answers submitted](images/09-task3-answers.png)

---

## Task 4 – Managing Virtual Machines

After learning about virtualization, you are hired to be responsible for the virtual environment at **AutoGalo**, a company that recently started using lab machines. They use an application called **Virtualization Manager**, which gives a clear view of the whole virtualization environment: each virtualized instance, the physical hosts, and actions to manage the VMs.

> 🚨 **Your first problem:** Everyone in the company stopped receiving emails today, and no one knows why.

### 🔎 Analyzing Lab Machine States

On the home screen there are three main sections:

| Section | What It Provides |
|---------|------------------|
| **Summary** | A general view of the state of the environment |
| **Lab Machines** | Details of each VM, with actions you can run on them |
| **Hosts** | Usage and performance details for each physical server |

Go to **Lab Machines** and look for the VM named **Mail-SERVER**. It has entered an **Error** state.

![Mail-SERVER highlighted in the Error state](images/10-mail-server-error-state.png)

Restart it with the **blue square button**.

![Restart button highlighted for Mail-SERVER](images/11-restart-vm-button.png)

After running again, it works correctly with no errors. ✅

---

### ➕ Creating a Lab Machine

After fixing the email server, you receive a task: **create a VM to host the marketing team's website**.

In the Lab Machines section, click the **+ Create VM** button at the top right.

![Create VM button highlighted](images/12-create-vm-button.png)

Fill out the form with the hardware the lab machine will use:

| Setting | Value |
|---------|-------|
| **Name** | `Marketing-VM` |
| **CPU Cores** | `4` |
| **Memory (GB)** | `8` |
| **Disk Size (GB)** | `100` |

Then click **Create VM**.

![Create Virtual Machine form filled in](images/13-create-vm-form.png)

Your new VM appears at the top of the Lab Machines list:

![Marketing-VM at the top of the list](images/14-marketing-vm-created.png)

---

### 📊 Analyzing Hardware Usage

Another routine task is managing the health of the physical servers and reporting status to your manager. Go to the **Hosts** section at the bottom of the page.

![Hosts section showing the physical servers](images/15-hosts-section.png)

By analyzing it, we can see:

| Host | Finding |
|------|---------|
| **HV-PROD-01** | Has the capacity to host more VMs |
| **HV-PROD-02** | Almost at **100% capacity**, so this should be reported |
| **HV-BACKUP-01** | **Disconnected** and hosting no VMs |

![Annotated hosts view](images/16-hosts-analysis-annotated.png)

---

### ❓ Questions

![Lab Machines list used to answer Q1 and Q2](images/17-q1-q2-lab-machines-list.png)

| # | Question | Answer |
|---|----------|--------|
| Q1 | What is the name of the lab machine that has been running for the longest time? | `Monitoring-SYS` |
| Q2 | What is the name of the lab machine that is using the biggest amount of memory? | `DB-Cluster-01` |

**Q3:** After solving the issue on `Mail-SERVER`, count the VMs in the **Running** state.

![Lab Machines list after restarting Mail-SERVER](images/18-q3-running-vms.png)

**Q4:** Check the **Hosts** section for the physical machine with the most VMs.

![Hosts view showing the VM count per host](images/19-q4-hosts-vm-count.png)

| # | Question | Answer |
|---|----------|--------|
| Q3 | How many VMs are in the running state after you solved the issue on `Mail-SERVER`? | `8` |
| Q4 | What is the name of the physical machine that is hosting most of the VMs? | `HV-PROD-02` |

![Task 4 answers submitted](images/20-task4-answers.png)

---

## Task 5 – Conclusion

You learned why virtualization is such a critical foundation in modern IT, both for **maximizing hardware efficiency** and for **safely isolating environments**.

### 📖 Key Terminology

| Term | Meaning |
|------|---------|
| **Virtualization** | Enables a single physical computer to act like multiple separate computers |
| **Hypervisor** | The "manager" software that makes and runs the virtual computers |
| **Lab Machine (VM)** | A whole virtual computer inside the real one, with its own system |
| **Container** | A small, isolated box for one app that shares the same system as the host |
| **Container Image** | A pre-packed recipe/template used to create containers |
| **Network Ports** | Special numbered entry points that apps use to talk over the network |

### ✅ Key Benefits of Virtualization

- 💰 Cost savings
- 📈 Better resource usage
- 🧪 Safe testing for cyber security
- ⚡ Faster deployment
- 🔧 Flexibility
- 📦 Portability
- 📊 Scalability
- 🖥️ Centralized management

### 🚀 Further Learning

Through hands-on practice, you saw how virtualization simplifies and accelerates application deployment, providing a fast and secure way to run applications consistently.

With these fundamentals, you are ready to explore **cloud concepts** in the **Cloud Computing Fundamentals** room, which uses virtualization, containerization, and automation to provide scalable, on-demand services.

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | I'm ready to Cloud! | No answer needed |

![Task 5 answer box](images/21-task5-answer-box.png)

---

## 💡 Key Takeaways

- Before virtualization, the rule was **"one server = one application"**, which was costly, underused, slow to deploy, and hard to scale.
- A **hypervisor** lets multiple **lab machines (VMs)** safely share one physical server, each isolated with its own OS.
- **Type 1** hypervisors run on the hardware (servers, data centers). **Type 2** hypervisors run inside an OS (learning, testing, home labs).
- **Containers** share the host's **kernel**, so they are lighter and faster than VMs, but they must match the host's OS type.
- **Docker** is the easiest way to run containers.
- In the Virtualization Manager, you can **restart failed VMs**, **create new ones**, and **monitor physical host capacity**.
- 🔐 **Security link:** Isolated VMs are how analysts safely test malware, and your own home lab (Phase 1 of my roadmap) will use Type 2 hypervisors like VirtualBox. Always isolate a guest machine when handling suspicious files.

---

## 🔗 Related Links

- 🎓 [TryHackMe: Virtualisation Basics](https://tryhackme.com/room/virtualisationbasics)
- 📘 Previous rooms: [Inside a Computer System](https://github.com/Dark-Stunner/TryHackme-Walkthrough/tree/main/Inside%20a%20Computer%20System) · [Computer Types](https://github.com/Dark-Stunner/TryHackme-Walkthrough/tree/main/Computer%20Types) · [Client-Server Basics](https://github.com/Dark-Stunner/TryHackme-Walkthrough/tree/main/Client%20-%20Server%20Basics)
- 🗺️ Part of my [Cybersecurity Roadmap](https://github.com/Dark-Stunner/Complete-Cybersecurity-Roadmap) (Phase 1: IT Foundations)

---

*📝 Written as part of my cybersecurity learning journey. Answers are included for reference.*
