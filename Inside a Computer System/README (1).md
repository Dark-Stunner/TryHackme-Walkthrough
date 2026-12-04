# 🖥️ TryHackMe Walkthrough: Inside a Computer System

![TryHackMe Room Banner](images/01-room-banner.png)

| | |
|---|---|
| **Room** | Inside a Computer System |
| **Module** | Computer Fundamentals (Pre Security) |
| **Room URL** | [https://tryhackme.com/room/insideacomputer](https://tryhackme.com/room/insideacomputer) |
| **Difficulty** | Beginner |
| **Topic** | The basic components of a computer system and how it boots |

> 📌 This room covers the basic components of a computer system.

> ⚠️ **Spoiler warning:** This write-up includes the room's answers and flags. Try the challenges yourself first.

---

## 📑 Table of Contents

- [Task 1: Introduction](#task-1--introduction)
- [Task 2: Inside a Computer System](#task-2--inside-a-computer-system)
- [Task 3: What Happens When You Press the Start Button?](#task-3--what-happens-when-you-press-the-start-button)
- [Task 4: Conclusion](#task-4--conclusion)
- [Key Takeaways](#-key-takeaways)

---

## Task 1 – Introduction

Welcome to the first room of the **Computer Fundamentals** module! Before we can talk about security, we first need to understand **what we are securing**.

### 🏰 The Castle Analogy

Before protecting a castle, we need to know its layout:

- Where are the **treasure room**, the **food storage**, and the **commander's quarters**?
- **Who** enters the castle, and **how** do they enter?
- **Who** is allowed to enter each room and take or put away treasure or food?

> **The bottom line:** Trying to defend what you don't understand is like defending a castle you have never seen.

In this room, we explore our "castle": what a computer is, its building blocks, and how they are connected. Don't worry about too much technical jargon or depth. We take it nice and easy and focus on the fundamentals.

### 🎯 Learning Objectives

After completing this room, you will be able to **recognize and understand the functions of various computing components**.

### ✅ Prerequisites

Motivated to step into the digital world of computing.

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | Let's get started! | No answer needed |

![Task 1 answer box](images/02-task1-answer-box.png)

---

## Task 2 – Inside a Computer System

Nearly every computer system you can think of includes, in one way or another, the **same building blocks**. Each part has its own job, and together they make the computer work.

Throughout this task, a relatable analogy is used: **the human body**. The image below shows the different PC components and their human counterparts.

![PC components and their human body analogies](images/03-components-human-analogy.png)

### 🧠 Quick Reference: Component vs. Human Analogy

| Component | Human Analogy | Job |
|-----------|---------------|-----|
| **Motherboard** | Skeleton and nervous system | Holds and connects all components |
| **CPU** | Part of the brain | Executes instructions |
| **RAM** | Short-term (working) memory | Temporary, fast-access data |
| **Storage (SSD/HDD)** | Long-term memory | Permanent data storage |
| **Network adapter** | Vocal cords | Communicates with other systems |
| **PSU** | Heart | Supplies power to all components |
| **GPU** | Visual cortex | Processes and outputs visual data |
| **I/O devices** | Senses | Input and output of information |

---

### 🧩 Motherboard

The motherboard is like our body's **skeleton and nervous system**. It holds all the different components in place and connects them. On a typical desktop motherboard, you'll see connectors that house the other components: a **CPU socket**, **RAM slots**, **expansion slots**, and various **ports**.

Every other component plugs into or connects through the motherboard.

![A typical desktop motherboard](images/04-motherboard.png)

---

### ⚙️ Central Processing Unit (CPU)

The CPU, often called the **processor**, is comparable to a part of our brain. Just like our brain continuously executes instructions (add numbers, pour milk in a bowl, and so on), a CPU does the same for a computer.

- Modern CPUs have **multiple cores** that handle instructions in **parallel**.
- The CPU connects to the motherboard via the **CPU socket**.

![A typical desktop CPU](images/05-cpu.png)

---

### 🧮 Random Access Memory (RAM)

RAM is comparable to our brain's **short-term or working memory**. When working on a task, we keep relevant information in mind temporarily. RAM does the same: it holds data that the CPU needs quick access to.

- RAM is **volatile**: when power is lost, all contents are gone.
- Modern RAM modules use technologies like **DDR5** or **DDR6** for increased speed and performance.

![A desktop RAM module](images/06-ram.png)

---

### 💾 Storage (SSD / HDD)

Solid State Drives (SSD) and Hard Disk Drives (HDD) are storage devices, comparable to our **long-term memory**. Just like fond memories are remembered permanently, data is saved long-term on storage devices.

| Type | How It Works | Characteristics |
|------|--------------|-----------------|
| **HDD** | Older technology with moving parts | Slower, but popular for large capacity at low cost |
| **SSD** | No moving parts, uses memory chips | Much faster speeds |

Storage connects via **SATA cables** or **PCI Express** slots.

The image below shows an HDD on the left-hand side and an SSD on the right-hand side.

![HDD (left) and SSD (right)](images/07-hdd-and-ssd.png)

---

### 🌐 Network Adapter

Just like we use our vocal cords to communicate with our environment, a network adapter lets computers **communicate with other systems**.

- Network adapters come in **wireless** and **wired** variants.
- Often they're embedded in the motherboard, but they can also be added as **expansion cards**.
- Network cards typically connect via **PCI Express** ports.

![A plug-in network card for desktops](images/08-network-adapter.png)

---

### 🔌 Power Supply Unit (PSU)

Every system needs power. Just as our heart pumps blood to our organs, a PSU supplies energy to all system components.

- The PSU is essential and needs careful consideration: if components need more power than the PSU can provide, **the system will fail**.
- It takes power from an outlet and distributes it via connectors such as the **main motherboard connector** and **Molex connectors**.

![A desktop PSU](images/09-psu.png)

---

### 🎮 Graphical Processing Unit (GPU)

The graphics card is comparable to the **visual cortex** of our brain. Our eyes pick up information and the visual cortex processes it into images. Similarly, the graphics card receives information from the operating system and programs, then outputs processed visual data to a monitor.

Graphics cards connect to **PCI Express** slots on the motherboard.

![A modern desktop graphics card](images/10-gpu.png)

---

### ⌨️ Input / Output Devices (I/O)

Just like we have senses to obtain information for our brains to process and act on, computers have **input and output devices**.

| Type | Examples |
|------|----------|
| **Input** | Keyboard, microphone, mouse, scanner |
| **Output** | Monitor, printer, speakers |

Common connectors for these peripherals include **USB**, **HDMI**, and **DisplayPort**.

![Basic I/O devices](images/11-io-devices.png)

---

### 🧪 Interactive Challenge

In this exercise, you drag and place each component onto the correct connector on the motherboard. Completing it shows you how PC components connect to the motherboard.

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | Give in the flag you received after completing the exercise | `THM{4llpccomp0n3nts1d3nt1f13d}` |

![Congratulations screen showing the flag](images/16-task2-congratulations-flag.png)

![Task 2 answer submitted](images/17-task2-answer-submitted.png)

---

## Task 3 – What Happens When You Press the Start Button?

Now that the core components are installed, it is time to **boot up the system**. We can compare this to how we wake up in the morning and do a quick check to see if everything is working. Only when everything is OK do we get up and start our day.

The image below shows the steps a computer system goes through before it shows you a working interface (in the form of an **Operating System**).

![Boot process: Power Button → Firmware Starts → POST → Select Boot Device → Start Bootloader](images/12-boot-process-flow.png)

### 🔄 The 5 Steps of the Boot Process

#### Step 1: Press the Power Button
When we press the power button, a signal is sent to the **PSU** to allow power to flow. Imagine our body being powered off when we sleep. Once we wake up and receive oxygen, our body starts pumping blood and boots up.

#### Step 2: Firmware Starts
Once the body has started up, our core components are running, but our brain is not yet conscious. Like our bodies, a computer contains **firmware** that allows all its components to start up.

The central system that manages this is the **Unified Extensible Firmware Interface (UEFI)**.

> 📝 **Note:** You will often see the term **BIOS** mentioned instead of UEFI. BIOS does the same job but has mainly been replaced by UEFI.

#### Step 3: Power-On Self Test (POST)
Now that our body is up and running, it is time to test if everything is functioning as it should. If something isn't, there will be some alarm signals. One of the routines that the UEFI loads is the **Power-On Self Test**, which tests whether every required component is **present, configured correctly, and functioning**.

#### Step 4: Select Boot Device
Our system searches for the location of its bootup routine to start our "consciousness". In a computer, the UEFI holds an **ordered list** that prioritizes which device to look at first for the operating system's boot routine.

#### Step 5: Initiate Bootloader
Now that the system knows where its "consciousness" is located, it initiates the "load routine" to start it. On the selected boot device, the **bootloader** is initiated. It transfers the **Operating System** from the boot device into **RAM**. Once the OS is loaded, the UEFI hands control of the components over to the OS.

### 🧪 Interactive Challenge: Drag & Drop the Boot Sequence

In this exercise, you drag the boot steps into the correct order.

![Drag and drop challenge: arranging the boot sequence](images/13-boot-sequence-challenge.png)

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | What is the flag that you received after completing the exercise? | `THM{pc5ucce55fully5t4rt3d}` |

![Boot Sequence Mastered screen showing the flag](images/18-task3-boot-sequence-mastered-flag.png)

![Task 3 answer box](images/14-task3-answer-box.png)

---

## Task 4 – Conclusion

We have covered the **core components of a computer system** and **how it boots up**. At the moment you may not realize it, but as you learn more cybersecurity concepts, you will often need to recall the function of each core component and how they interact.

> 🔐 **Security link:** The boot process is a very important concept later on, because it is **sometimes targeted by hackers**.

Now that we know the insides of a computer, the next step is to see how different combinations and specializations of these components lead to diverse types of computer systems. Continue to the next room, **Computer Types** (coming soon).

### ❓ Questions

| # | Question | Answer |
|---|----------|--------|
| Q1 | I am ready to discover the different types of computer systems and their function! | No answer needed |

![Task 4 answer box](images/15-task4-answer-box.png)

---

## 💡 Key Takeaways

- Every computer is built from the **same core building blocks**: motherboard, CPU, RAM, storage, network adapter, PSU, GPU, and I/O devices.
- The **motherboard** connects everything, the **CPU** processes instructions, **RAM** is fast but volatile, and **storage** keeps data permanently.
- The **PSU** must supply enough power for all components, or the system will fail.
- The boot process runs in order: **Power button → UEFI/BIOS → POST → Select boot device → Bootloader → OS**.
- The bootloader loads the **OS into RAM**, and then UEFI hands control to the OS.
- Understanding the boot process matters for security because **attackers sometimes target it**.
- You can't defend what you don't understand. Knowing the "castle" comes first.

---

## 🔗 Related Links

- 🎓 [TryHackMe: Inside a Computer System](https://tryhackme.com/room/insideacomputer)
- 🗺️ Part of my [Cybersecurity Roadmap](https://github.com/Dark-Stunner/Complete-Cybersecurity-Roadmap) (Phase 1: IT Foundations)

---

*📝 Written as part of my cybersecurity learning journey. Answers and flags are included for reference.*
