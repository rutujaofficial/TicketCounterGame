# TicketCounterGame
# 🎟️ Ticket Counter (Answer to Sell) — DSA Game

An interactive browser-based game demonstrating **Queue (FIFO)** and **Array** data structures. You play as a theatre ticket seller who must answer Data Structures & Algorithms questions asked by customers standing in line before their anger meter fills up.

## 🚀 Live Demo
Play the game directly in your browser:  
👉 **[https://rutujaofficial.github.io/TicketCounterGame/](https://rutujaofficial.github.io/TicketCounterGame/)**

---

## 🧠 Data Structures Used
* **Queue (FIFO — First-In, First-Out):** Manages the customer line (`enqueue()` adds customers to the `REAR`, `dequeue()` serves and removes the customer at the `FRONT`).
* **Array:** Stores the DSA question bank (`questionBank`), containing questions, multiple-choice options, and correct answer indices.

---

## 🎮 Game Rules
1. Customers line up in a **FIFO Queue** from **FRONT** to **REAR**.
2. The front customer asks a random DSA question from the **Array** question bank.
3. **Correct Answer:** The customer buys a ticket (+20 points) and is **dequeued** from the line.
4. **Wrong Answer / Delay:** The front customer's anger meter increases over time and jumps on wrong answers.
5. **Anger Full (100%):** The customer leaves angry (**dequeued**) and you lose **1 life** (out of 3).
6. **Win Condition:** Serve all customers in the queue before losing all 3 lives.

---

## 🛠️ Tech Stack
* **HTML5** — Game layout and structure
* **CSS3** — Styling, animations, and anger progress bars
* **JavaScript (ES6)** — Queue operations (`push`/`shift`), array lookups, and timer logic

---

## 💻 How to Run Locally
1. Clone or download this repository:
   ```bash
   git clone [https://github.com/rutujaofficial/TicketCounterGame.git](https://github.com/rutujaofficial/TicketCounterGame.git)
