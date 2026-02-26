# 🚚 Freight & Inventory Optimization Models

This repository contains two applied optimization projects developed for BAN 630 – Optimization for Analytics.

The projects demonstrate linear programming and multi-objective modeling for real-world operational decision-making.

---

# 1️⃣ Caterpillar – Freight Forwarder Optimization

## 📌 Business Problem

Caterpillar’s Asia Distribution Centre must assign daily shipments to three freight forwarders (FF1, FF2, FF3).

Each forwarder differs in:

- Freight cost  
- Estimated transit time  
- On-Time Performance (OTP)  

Additionally, Caterpillar imposes a risk constraint:
- No forwarder can receive more than 60% of total daily freight expenditure.

The current approach is heuristic-based.  
The goal was to develop a more rigorous optimization model.

---

## 🎯 Potential Objectives Explored

1. **Minimize Total Freight Cost**  
2. **Minimize Total Transit Time**  
3. **Maximize On-Time Performance (OTP)**  
4. **Multi-Objective Tradeoff Model**  
   (Weighted balance of cost, speed, and reliability)

---

## 📊 Optimization Results

Two models were implemented:

### ✔ Objective 1 – Minimize Cost
- Minimum total freight cost: **$38,208**

### ✔ Objective 2 – Minimize Transit Time
- Total transit time: **27 days**
- Average per country: **2.7 days**

This demonstrates the tradeoff between cost efficiency and service speed.

---

## 💡 Key Insight

- Cost minimization increases transit time.
- Speed optimization increases cost.
- A weighted multi-objective model provides a practical balance for managerial decision-making.
- The 60% spending cap ensures risk diversification.

---

# 2️⃣ Hiland’s Appliances – Inventory Optimization

## 📌 Business Problem

Hiland’s Appliances must determine optimal stocking quantities for:

- Laptops  
- TVs  
- Refrigerators  
- Microwaves  
- Ranges  

Subject to:

- Capital limit ($750,000)  
- Floor space limit (10,000 sq ft)  
- Minimum product mix constraints  

Objective: **Maximize total profit margin.**

---

## 📊 Optimal Stocking Strategy

| Product       | Units |
|---------------|-------|
| Laptop        | 64    |
| TV            | 123   |
| Refrigerator  | 335   |
| Microwave     | 31    |
| Range         | 62    |

**Maximum Profit: $65,850**

---

## 📈 Sensitivity & Negotiation Analysis

Key Findings:

- At $750,000 capital, profit caps at ~$68,530 even if floor space increases.
- Capital is the primary bottleneck at lower investment levels.
- Increasing both capital and floor space together unlocks higher profit potential.
- At $950,000 capital and expanded space, profit reaches ~$86,850.

---

# 🛠 Techniques Used

- Linear Programming (LP)
- Multi-Objective Optimization
- Constraint Modeling
- Sensitivity Analysis
- Resource Allocation Modeling

---

# 🎯 Skills Demonstrated

- Multi-objective decision modeling
- Cost-service tradeoff analysis
- Risk diversification constraints
- Capital & space allocation optimization
- Managerial interpretation of LP results

---

These projects demonstrate how optimization can improve freight allocation decisions and retail inventory planning under operational constraints.
