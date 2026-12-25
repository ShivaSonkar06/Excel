<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=220&section=header&text=Fundamental%20Booster&fontSize=48&animation=fadeIn" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=24&pause=1000&color=217346&center=true&vCenter=true&width=650&lines=PR.+1+Excel+Project;Grades+%7C+Discounts+%7C+Salaries;Lookups+%2B+Logic+%2B+Analysis" alt="Typing animation"/>

![Excel](https://img.shields.io/badge/Excel-365-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)
![Sheets](https://img.shields.io/badge/Data_Sheets-3-blue?style=for-the-badge)
![Records](https://img.shields.io/badge/Records-60-orange?style=for-the-badge)

</div>

---

## 📚 Table of Contents
- [Overview](#-overview)
- [Students Grade](#-students-grade)
- [Sales Data](#-sales-data)
- [Employee Data](#-employee-data)
- [Grading and Discount Rules](#-grading-and-discount-rules)
- [Assumptions](#-assumptions)

## 🚀 Overview
Students, Sales aur Employee ke data par Excel formulas se analysis. Har sheet me 20 records hain.

~~~mermaid
graph LR
    A[📥 Raw Data] --> B[🎨 Formatting]
    B --> C[🧠 Logic]
    C --> D[🔍 Lookups]
    D --> E[📈 Analysis]
~~~

---

## 🎓 Students Grade

| Task | Formula | Result |
|---|---|---|
| Average | `=ROUND(AVERAGE(C2:E2),2)` | Har student |
| Grade | `Nested IF` | A, B, C, D |
| Math & Science > 80 | `IF + AND` | 1012, 1013, 1020 |
| Average > 60 count | `COUNTIFS` | 16 |
| Math > 50 count | `COUNTIFS` | 19 |
| Math > 60 average | `AVERAGEIFS` | 82.26 |
| Name by ID | `VLOOKUP` | Student 13 |
| Dynamic column total | `INDIRECT` | Math: 1604 |
| Top students (> 80) | `FILTER` | 1012, 1013 |
| Name handling | `LEFT` `FIND` `UPPER` `LOWER` | Text columns |
| Days gap | `=F2-$F$2` | Absolute reference |

---

## 💰 Sales Data

| Task | Function | Result |
|---|---|---|
| Discount and final amount | `Nested IF` | Har sale |
| Discount eligibility | `IF + OR` | Yes / No |
| Product price | `VLOOKUP` | Printer: 17428 |
| Person 5, March 2023 | `INDEX + MATCH` | 43388 |
| Person 8 performance | `XLOOKUP` | 46429 |
| First Mouse position | `XMATCH` | 3 |
| East + Keyboard total | `SUMIFS` | 80349 |
| Last 5 sales | `OFFSET` | 149698 |
| First to last sale | Date difference | 285 days |
| Amount with tax | `ROUND` `CEILING` `FLOOR` | 18% tax |

---

## 👨‍💼 Employee Data

| Task | Function | Result |
|---|---|---|
| Salary by ID | `XLOOKUP` | 3010: 107877 |
| ID by name | `INDEX + MATCH` | 3010 |
| Joining year | `YEAR` | Har employee |
| Experience | `IF` `DATEDIF` `TODAY` | Years |
| Age | `DATEDIF` | Sample DOB se |

---

## 🏆 Grading and Discount Rules

| Average | Grade |
|:---:|:---:|
| 80+ | 🟢 A |
| 70 se 80 se kam | 🔵 B |
| 60 se 70 se kam | 🟡 C |
| 50 se 60 se kam | 🟠 D |
| 50 se kam | 🔴 F |

| Sale Amount | Discount |
|:---:|:---:|
| 40,000+ | 10% |
| 20,000 se 40,000 se kam | 5% |
| 20,000 se kam | 0% |

---

## 📌 Assumptions
<details>
<summary><b>Click karke dekho</b></summary>

- DOB data me nahi tha, isliye sample dates hain
- Product code nahi tha, isliye Sales ID use ki hai
- Discount aur tax rates example ke liye hain

</details>

## 👤 Author
**Your Name** | Roll No: ____

<div align="center">

### ⭐ Thank you for visiting!

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=120&section=footer" width="100%"/>

</div>
